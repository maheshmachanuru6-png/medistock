# MediStock

MediStock is a Flask hospital medicine inventory application with role-based access, batch-level expiry tracking, audited stock movements, supplier and purchase-order management, and optional DynamoDB/SNS integration.

## Features

- Dashboard with stock totals, category chart, monthly movement, low-stock, expired, and near-expiry alerts.
- Medicine catalog with search, category filters, sorting, pagination, batch details, expiry dates, and CSV/PDF reports.
- Audited stock-in, stock-out, and signed stock adjustments; stock cannot go negative and expired batches cannot be issued.
- Supplier directory and purchase orders; receiving a pending order records stock-in and an audit transaction.
- Dedicated **Supplier ordering** page with catalog prices, quick medicine selection, supplier-specific order history, and carrier tracking.
- Public username/email/password sign-up on the home page; the first account becomes Admin and later sign-ups default to Pharmacist. Pharmacists can place and track their own supplier orders, but cannot manage supplier records, receive orders, or update another user's order. Admins can create accounts with any supported role.
- CSRF-protected forms, password hashing, session controls, server-side role checks, and confirmation on destructive actions.
- Local SQLite mode for development; DynamoDB and SNS using the EC2 instance role in AWS.

## Requirements

- Python 3.10 or later.
- For AWS mode: an AWS account, configured AWS CLI or an EC2 instance profile, and access to DynamoDB. SNS is optional.

## Run locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Set a unique secret in `.env`. For example:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Load environment variables and start the development server:

```bash
set -a
source .env
set +a
python app.py
```

Open <http://127.0.0.1:5000>. Use the home page tabs to sign in or create an account. The first account becomes Admin; subsequent self-registered accounts receive the Pharmacist role. Administrators can create Inventory Manager and additional role accounts under **User access**. Public sign-up is intended for trusted/private deployments: Pharmacists can issue stock and place their own supplier orders, so use network access controls before exposing the app publicly.

SQLite data is stored in `instance/medistock.db`; it is excluded from Git. Set `DATABASE_BACKEND=dynamodb` to use AWS instead. Do not put AWS credentials in `.env` on EC2; use the instance profile.

To populate a local SQLite development database with an idempotent sample catalog (nine medicine batches and four suppliers), run:

```bash
.venv/bin/python scripts/seed_demo_data.py
```

The script only adds missing demo batches/suppliers and preserves existing records. It refuses to write sample data when the configured backend is DynamoDB.

## AWS DynamoDB setup

Use the same region and prefix in table creation and application configuration. The default names are `MediStockUsers`, `MediStockMedicines`, `MediStockSuppliers`, `MediStockStockTransactions`, `MediStockNotifications`, and `MediStockPurchaseOrders`.

```bash
export AWS_REGION=us-east-1
export DYNAMODB_TABLE_PREFIX=MediStock
python scripts/create_dynamodb_tables.py
```

The script creates the six on-demand tables and GSIs used for common access patterns:

| Table | Partition key | Secondary indexes |
|---|---|---|
| Users | `user_id` | `role-created-index` (`role`, `created_at`) |
| Medicines | `medicine_id` | `category-expiry-index` (`category`, `expiry_date`); `supplier-batch-index` (`supplier_id`, `batch_number`) |
| Suppliers | `supplier_id` | `email-index` (`email`) |
| StockTransactions | `transaction_id` | `medicine-date-index` (`medicine_id`, `transaction_date`); `type-date-index` (`transaction_type`, `transaction_date`) |
| Notifications | `notification_id` | `status-created-index` (`status`, `created_at`) |
| PurchaseOrders | `order_id` | `supplier-date-index` (`supplier_id`, `order_date`); `status-date-index` (`delivery_status`, `order_date`) |

All records are keyed by their table's ID. Money is stored as DynamoDB numbers; dates and timestamps are ISO-8601 strings. The current repository adapter paginates DynamoDB scans when building dashboard-wide summaries. For very large inventories, route list and report queries through the supplied GSIs rather than scanning the full table.

### IAM least privilege

Create an EC2 instance role and attach a policy like the following, changing region, account ID, table prefix, and optional SNS topic. This application needs reads/writes on its six tables, transactions for atomic stock movement, and `Publish` only when SNS is configured.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "MediStockTables",
      "Effect": "Allow",
      "Action": [
        "dynamodb:DescribeTable",
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem",
        "dynamodb:DeleteItem",
        "dynamodb:Scan",
        "dynamodb:Query",
        "dynamodb:TransactWriteItems"
      ],
      "Resource": [
        "arn:aws:dynamodb:REGION:ACCOUNT_ID:table/MediStock*",
        "arn:aws:dynamodb:REGION:ACCOUNT_ID:table/MediStock*/index/*"
      ]
    },
    {
      "Sid": "MediStockNotifications",
      "Effect": "Allow",
      "Action": ["sns:Publish"],
      "Resource": "SNS_TOPIC_ARN"
    }
  ]
}
```

The application uses the standard Boto3 credential provider chain. On EC2, credentials are obtained from the instance profile; no long-term access keys are stored in the application or browser.

## SNS alerts

1. Create an SNS Standard topic and subscribe the staff email addresses or endpoint that should receive inventory alerts.
2. Confirm the subscription.
3. Give the EC2 role `sns:Publish` on that topic only.
4. Set `SNS_TOPIC_ARN` and `AWS_REGION` in the service environment.

The dashboard checks stock and expiry thresholds and writes each alert to the Notifications table. Low-stock conditions are evaluated at or below minimum; expiry notifications cover expired batches and the next 90 days. Notification records use stable per-medicine/batch keys (low-stock reminders are deduplicated per day) to avoid repeated sends on every dashboard visit. SNS publishing failures are logged and recorded as failed so a later dashboard check can retry. Without an SNS ARN, alerts remain in-app.

## EC2 deployment

1. Launch a supported Linux EC2 instance in the same AWS region; restrict inbound access to SSH from trusted IPs and HTTPS via a load balancer or reverse proxy.
2. Attach the least-privilege instance role above. Create the DynamoDB tables and (optionally) SNS topic.
3. Install Python, Git, and a reverse proxy such as Nginx. Clone the private GitHub repository onto the instance.
4. Create a virtual environment and install requirements:

   ```bash
   python3 -m venv .venv
   . .venv/bin/activate
   pip install -r requirements.txt
   ```

5. Configure a service environment outside the repository:

   ```text
   SECRET_KEY=<unique random secret>
   FLASK_DEBUG=0
   COOKIE_SECURE=1
   DATABASE_BACKEND=dynamodb
   AWS_REGION=<region>
   DYNAMODB_TABLE_PREFIX=MediStock
   SNS_TOPIC_ARN=<optional topic ARN>
   ```

   Use a systemd `EnvironmentFile` with owner-only permissions; do not use `.env` for production secrets. Set `SECRET_KEY` before starting: production startup intentionally refuses the development default.

6. Run behind a TLS-terminating reverse proxy using Gunicorn, for example:

   ```bash
   .venv/bin/gunicorn --workers 2 --bind 127.0.0.1:8000 'app:app'
   ```

   Configure systemd to restart the process, Nginx to proxy HTTPS requests to `127.0.0.1:8000`, and enable security updates and log rotation. Use HTTPS so secure session cookies work.
7. Visit the site and create the initial administrator account. Review the public-signup security note above before exposing the deployment to the public internet.

## GitHub updates

Keep secrets, the SQLite database, and virtual environments out of Git (see `.gitignore`). Push source to a private GitHub repository. To deploy an update, pull the approved revision on EC2, install any updated requirements, and restart the systemd service. For automated deployment, use GitHub Actions with AWS OIDC federation and a narrowly scoped deployment role; do not save long-lived AWS access keys as repository secrets.

## Tests

```bash
.venv/bin/python -m pytest -q
```

Tests use isolated in-memory SQLite and do not require AWS credentials.

## Operational notes

- DynamoDB on-demand backups/PITR should be enabled for production. Test restore procedures into a separate table before relying on backups.
- App records are not a substitute for clinical or pharmacy-system validation. Review regulatory, retention, privacy, and operational requirements before production use.
- Medicine create/edit and stock movement are separate: editing a medicine never silently changes its quantity.
- PDFs require ReportLab; CSV is available as a spreadsheet-friendly export.
# medistock
