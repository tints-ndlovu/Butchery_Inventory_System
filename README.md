# butchery_inventory_system
#Inventory system that tracks the whole store inventory and gives back feed back

# Butchery Inventory Management API

This is a Django REST API that helps manage a butchery’s stock.
It allows users to register, log in, and manage their own inventory items.
It’s part of my backend capstone project.

# Butchery Inventory Management API

This is a **Django REST Framework (DRF)** project that allows users to manage their store inventory.  
Users can register, log in, and perform CRUD (Create, Read, Update, Delete) operations on their own inventory items.  
The API also tracks changes in item quantities (when stock increases or decreases).


## Features

- User registration and authentication (JWT tokens)  
- CRUD operations for inventory items  
- View and filter inventory lists  
- Track and view inventory change history  
- Pagination for easier browsing  
- Permissions: only logged-in users can manage their own inventory


##  Technologies Used

- Python 3
- Django
- Django REST Framework
- Simple JWT (for authentication)
- SQLite (default database)


##  Installation Steps

1. **Clone the repository**
   git clone https://github.com/tints-ndlovu/butchery_inventory_system.git
   cd butchery_inventory_system

2. **Create and activate a virtual environment**
   python -m venv venv
   venv\Scripts\activate   # On Windows
   # source venv/bin/activate  (On Mac/Linux)
 
3. **Install dependencies**
   pip install -r requirements.txt

4. **Run migrations**
   python manage.py makemigrations
   python manage.py migrate

5. **Start the server**
   python manage.py runserver

## Authentication (Using JWT)

Before using most endpoints, you need to register and get a token.

1. **Register**

**POST** /register/

Example body:
{
  "username": "Test1",
  "email": "Test1@example.com",
  "password": "mypassword"
}

2. **Get Token**

**POST** /token/

Example body:
{
  "username": "Test1",
  "password": "mypassword"
}

You will receive:
{
  "access": "your_access_token",
  "refresh": "your_refresh_token"
}

Copy and use this access token for all protected endpoints.

## Inventory Endpoints

1. **Get all items (with pagination)**

**GET** /inventory/

Optional filters:
/inventory/?category=meat
/inventory/?search=beef
/inventory/?ordering=price

These filters will work according to the categories, prices and names of products that each user has in their inventory.

2. **Add an item**

**POST** /inventory/

{
  "name": "Beef Steak",
  "description": "Fresh beef steak",
  "quantity": 20,
  "price": 120,
  "category": "Meat"
}

3. **Update item**

**PUT/PATCH** /inventory/{id}/

4. **Delete item**

**DELETE** /inventory/{id}/

## Track Inventory Changes

**GET** /changes/

Shows all quantity changes (restocks or reductions).

## Pagination Example

Default page size: 10

You can change the page size using query params:
/inventory/?page=2
/inventory/?page_size=5

## Testing with Postman

1. Register a new user

2. Get the token

3. Add the token in Postman under Authorization → Bearer Token

4. Test CRUD operations on /inventory/

5. View change logs on /changes/

## Project Structure

butchery_inventory_system/
│
├── inventory/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   ├── urls.py
│
├── butchery_inventory_system/
│   ├── settings.py
│   ├── urls.py
│
└── templates/
    └── index.html

## Project Notes 

• You must log in to manage inventory.

• The access token expires so you have to go to the /token/ to request a new one.

• Each user sees only their own items.

• Use the Authorization: Bearer <your_token> header in Postman.

• You can extend this project later by adding:

    • Email alerts for low stock

    • Supplier management

    • Inventory reports

