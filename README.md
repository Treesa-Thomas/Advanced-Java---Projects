# Inventory Tracking System (Spring Boot + MySQL)

## Setup
1. Import into Eclipse: File → Import → Existing Maven Project.
2. Create MySQL database:
   ```sql
   CREATE DATABASE inventory_db;
   ```
3. Update `application.properties` with your MySQL credentials.
4. Run the project:
   - Right-click `InventoryTrackingSystemApplication.java` → Run As → Java Application.
5. Test APIs using Postman or curl:
   - `POST /api/suppliers`
   - `POST /api/products`
   - `GET /api/products`
   - `GET /api/products/supplier/{supplierId}`

### Note
This project runs on port **9091** (not 8080) to avoid conflicts with Jenkins.
