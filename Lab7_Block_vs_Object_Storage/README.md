# Lab 7 – Block vs Object Storage (Ceph & MinIO)

## Objective

Learn the difference between Block Storage and Object Storage by building a simple e-commerce application that stores database records separately from uploaded images.

---

## Date Started

18 March 2026

## Date Completed

18 March 2026

---

## Technologies, Tools, or Software Used

* Docker
* Docker Compose
* Flask
* MinIO
* SQLite
* Ceph RBD (simulated using a local block volume)

---

## What I Implemented

* Ran a multi-container application using Docker Compose
* Started the Flask web application and MinIO dashboard
* Created a MinIO bucket using my SRN
* Uploaded product images
* Stored product details in SQLite
* Added custom metadata to uploaded objects
* Verified metadata through the MinIO dashboard
* Explored block storage and object storage behaviour
* Queried the database to verify stored records

---

## Steps I Followed

1. Created the project folder and extracted the lab files.
2. Updated the bucket name to my SRN.
3. Started all services using Docker Compose.
4. Verified the Flask application and MinIO dashboard.
5. Logged into MinIO and created a bucket.
6. Uploaded the first image.
7. Checked the block storage directory.
8. Queried the SQLite database.
9. Modified the application to include object metadata.
10. Rebuilt and restarted the containers.
11. Uploaded a second image with metadata.
12. Verified metadata in the MinIO dashboard.
13. Confirmed both images were stored successfully.

---

## Project Structure

```text id="vy8ozw"
PES1UG23AM099/
├── docker-compose.yml
├── app.py
├── my_block_data/
├── requirements.txt
└── other project files
```

---

## Commands Used

```bash id="qmbsv7"
# Start the application
docker-compose up --build

# Upload first image
curl -X POST \
-F "name=Phone" \
-F "price=500" \
-F "image=@dhri.jpg" \
http://localhost:5001/product

# Upload second image
curl -X POST \
-F "name=Phone" \
-F "price=500" \
-F "image=@dhri1.jpg" \
http://localhost:5001/product

# Query SQLite database
docker exec -it storage-lab-webapp-1 python -c "
import sqlite3
conn = sqlite3.connect('/mnt/block_volume/ecommerce.db')
cursor = conn.cursor()
cursor.execute('SELECT * FROM product')
print(cursor.fetchall())
conn.close()
"

# Stop and restart MinIO
docker-compose stop minio
docker-compose start minio
```

---

## Problems I Faced

* Default Flask port was unavailable.
* Metadata was not visible after modifying the code.
* Needed to rebuild containers after application changes.

---

## How I Solved Them

* Used the configured application port.
* Rebuilt and restarted the Docker containers.
* Verified configuration before testing again.

---

## Testing and Verification

* Verified that the Flask application was running.
* Logged into MinIO and confirmed bucket creation.
* Checked that uploaded images appeared in the bucket.
* Confirmed that only the database file existed in block storage.
* Queried the SQLite database for stored records.
* Verified custom metadata through the MinIO dashboard.
* Confirmed that both uploaded images were available.

---

## Results or Output

* Flask application running successfully.
* MinIO bucket created and accessible.
* Images stored in object storage.
* Product information stored in the SQLite database.
* Custom metadata successfully attached to uploaded objects.
* Block storage contained only the database file.
* Both storage methods worked together as expected.

---

## Key Learnings

* Block Storage is suitable for structured data such as databases.
* Object Storage is suitable for unstructured data such as images and videos.
* Object Storage supports custom metadata.
* Block and Object Storage are often used together in real-world applications.
* Docker Compose simplifies multi-container deployments.
* Persistent storage allows data to survive container restarts.

---

## Things to Remember for the Future

* Restart or rebuild containers after changing application code.
* Ensure the bucket name matches the application configuration.
* Check Docker Compose environment variables for credentials.
* Verify custom metadata configuration before uploading files.
* Use appropriate tools to inspect database files.

---

## Possible Improvements

* Use a real Ceph storage cluster.
* Build a frontend for product management.
* Add health checks to the Docker services.
* Explore MinIO versioning and lifecycle policies.
* Test storage scalability with larger datasets.
