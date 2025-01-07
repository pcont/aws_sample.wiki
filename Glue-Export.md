Exporting AWS Glue jobs, crawlers, and related resources from one AWS account to another while updating database credentials involves a step-by-step process. Below is a guide tailored to your requirement, with the region set to `us-east-2`.

---

### **Step 1: Export AWS Glue Resources from Source Account**
You can export Glue resources (jobs, crawlers, and Data Catalog metadata) using the AWS CLI in the source account.

#### **Export Glue Jobs**
1. List all Glue jobs:
   ```bash
   aws glue list-jobs --region us-east-2 > glue_jobs_list.json
   ```

2. Get details of each job:
   ```bash
   for job in $(jq -r '.JobNames[]' glue_jobs_list.json); do
       aws glue get-job --job-name "$job" --region us-east-2 > "${job}_job.json"
   done
   ```

#### **Export Crawlers**
1. List all Glue crawlers:
   ```bash
   aws glue list-crawlers --region us-east-2 > glue_crawlers_list.json
   ```

2. Get details of each crawler:
   ```bash
   for crawler in $(jq -r '.CrawlerNames[]' glue_crawlers_list.json); do
       aws glue get-crawler --name "$crawler" --region us-east-2 > "${crawler}_crawler.json"
   done
   ```

#### **Export Data Catalog**
Export databases, tables, and partitions (if needed):
1. List all databases:
   ```bash
   aws glue get-databases --region us-east-2 > databases.json
   ```

2. For each database, export its tables:
   ```bash
   for db in $(jq -r '.DatabaseList[].Name' databases.json); do
       aws glue get-tables --database-name "$db" --region us-east-2 > "${db}_tables.json"
   done
   ```

---

### **Step 2: Modify Exported Configurations**
After exporting the resources, you need to update them to suit the target account.

#### **Update Database Credentials**
- Locate the database connections in the job or crawler JSON files.
- Update the following:
  - Database connection strings (e.g., `jdbc:mysql://<new-database-endpoint>`).
  - Authentication credentials (`username` and `password`).

#### **Update IAM Roles**
Replace the `Role` field with the ARN of an IAM role in the target account that has the required Glue permissions.

#### **Adjust S3 Paths**
Update any S3 paths in the JSON files to point to the buckets in the target account.

---

### **Step 3: Import AWS Glue Resources into Target Account**
Use the updated JSON files to recreate Glue jobs, crawlers, and Data Catalog metadata in the target account.

#### **Create Glue Jobs**
For each updated job JSON file:
```bash
aws glue create-job --cli-input-json file://<job_file>.json --region us-east-2
```

#### **Create Crawlers**
For each updated crawler JSON file:
```bash
aws glue create-crawler --cli-input-json file://<crawler_file>.json --region us-east-2
```

#### **Recreate Data Catalog**
Recreate databases:
```bash
aws glue create-database --cli-input-json file://<database_file>.json --region us-east-2
```
Recreate tables:
```bash
aws glue create-table --cli-input-json file://<table_file>.json --region us-east-2
```

---

### **Step 4: Update Secure Credentials in Target Account**
If Glue jobs require database credentials, store them securely in the target account:
1. Use **AWS Secrets Manager**:
   - Create a secret containing the new credentials.
   - Update the Glue job configuration to fetch credentials from Secrets Manager.

2. Alternatively, use **AWS Systems Manager Parameter Store** to store and retrieve the credentials.

---

### **Step 5: Verify and Test**
- Run the crawlers to populate the Data Catalog.
- Execute Glue jobs to verify they work with the updated database credentials and S3 paths.

---

### **Additional Notes**
- **IAM Permissions**: Ensure the target account IAM roles and policies have permissions for Glue, Secrets Manager, S3, and database access.
- **Automation**: Use scripts with AWS SDKs (e.g., Python Boto3) for exporting and importing Glue resources.

Let me know if you need help with any specific CLI commands or Python scripts for automation!
