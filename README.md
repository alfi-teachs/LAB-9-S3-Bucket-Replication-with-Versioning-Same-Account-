# LAB-9-S3-Bucket-Replication-with-Versioning-Same-Account-
Implementing S3 Replication Between Source and Destination Buckets

https://www.youtube.com/watch?v=Yg5KlyXIT4I&t=4s

# What you’ll learn

How replication works between two S3 buckets

Why versioning is required

What happens on upload vs delete

The concept of delete markers (important interview point)

# Step 1: Create Source Bucket

Go to S3 → Create bucket

Name: source-bucket-alfia

Region: same region (recommended)

Enable Versioning (very important)

# Step 2: Create Destination Bucket

Create another bucket

Name: destination-bucket-alfia

Enable Versioning here also

# Step 3: Configure Replication Rule

Go to Source Bucket → Management → Replication → Create rule

Configuration:

Rule name: replication-rule-1

Scope: Apply to all objects

Destination:

Choose: Bucket in this account

Select: destination-bucket-alfia

# Step 4: IAM Role

Choose: Create new IAM role

AWS will auto-create role like:
s3-replication-role-xxxx

This role gives permission to copy objects

Save the rule.

# Step 5: Test Replication

Upload a file in source bucket:

Example: test1.txt

👉 Wait a few seconds
👉 Go to destination bucket

✔️ You should see the same file automatically

# Step 6: Test Delete Behavior (Important)

Now delete the file from source bucket.

What happens:

File is NOT deleted in destination bucket

Instead, AWS adds something called a delete marker in source

# Key Concept (Very Important)

Replication does:

✅ Copy new objects

✅ Copy updated versions

But:

❌ Does NOT delete objects in destination (by default)

Why?

Because of Versioning

When you delete:

S3 does NOT remove object permanently

It adds a delete marker

Replication doesn’t sync that delete unless you enable special settings

# Optional (Advanced Setting)

If you want deletes to replicate:

Edit replication rule

Enable:
Delete marker replication

Then:

Deleting in source → also deletes in destination

# Final Result Summary

Upload → replicated ✅

Modify → replicated ✅

Delete → NOT deleted ❌ (unless enabled)
