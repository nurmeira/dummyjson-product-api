# DummyJSON Product API Documentation

## Overview

DummyJSON provides fake REST API endpoints for testing and prototyping applications.  
This documentation covers the endpoint to retrieve detailed information for a single product.

---

## Base URL

https://dummyjson.com

---

**Description:**  
Returns detailed information about a product based on its ID.

---

## Path Parameter

| Parameter | Type    | Required | Description       |
| --------- | ------- | -------- | ----------------- |
| id        | integer | Yes      | Unique product ID |

---

## Example Request

GET https://dummyjson.com/products/1

---

## Example Response (200 - Success)

```json
{
    "id": 1,
    "title": "Essence Mascara Lash Princess",
    "description": "The Essence Mascara Lash Princess is a popular mascara known for its volumizing and lengthening effects. Achieve dramatic lashes with this long-lasting and cruelty-free formula.",
    "category": "beauty",
    "price": 9.99,
    "discountPercentage": 10.48,
    "rating": 2.56,
    "stock": 99,
    "tags": [
        "beauty",
        "mascara"
    ],
    "brand": "Essence",
    "sku": "BEA-ESS-ESS-001",
    "weight": 4,
    "dimensions": {
        "width": 15.14,
        "height": 13.08,
        "depth": 22.99
    },
    "warrantyInformation": "1 week warranty",
    "shippingInformation": "Ships in 3-5 business days",
    "availabilityStatus": "In Stock",
    "reviews": [
        {
            "rating": 3,
            "comment": "Would not recommend!",
            "date": "2025-04-30T09:41:02.053Z",
            "reviewerName": "Eleanor Collins",
            "reviewerEmail": "eleanor.collins@x.dummyjson.com"
        },
        {
            "rating": 4,
            "comment": "Very satisfied!",
            "date": "2025-04-30T09:41:02.053Z",
            "reviewerName": "Lucas Gordon",
            "reviewerEmail": "lucas.gordon@x.dummyjson.com"
        },
        {
            "rating": 5,
            "comment": "Highly impressed!",
            "date": "2025-04-30T09:41:02.053Z",
            "reviewerName": "Eleanor Collins",
            "reviewerEmail": "eleanor.collins@x.dummyjson.com"
        }
    ],
    "returnPolicy": "No return policy",
    "minimumOrderQuantity": 48,
    "meta": {
        "createdAt": "2025-04-30T09:41:02.053Z",
        "updatedAt": "2025-04-30T09:41:02.053Z",
        "barcode": "5784719087687",
        "qrCode": "https://cdn.dummyjson.com/public/qr-code.png"
    },
    "images": [
        "https://cdn.dummyjson.com/product-images/beauty/essence-mascara-lash-princess/1.webp"
    ],
    "thumbnail": "https://cdn.dummyjson.com/product-images/beauty/essence-mascara-lash-princess/thumbnail.webp"
}
```
---

## Response Fields

| Field                  | Type     | Description                     |
|------------------------|----------|---------------------------------|
| id                     | integer  | Unique product identifier       |
| title                  | string   | Product name                    |
| description            | string   | Product description text        |
| category               | string   | Category the product belongs to |
| price                  | number   | Product price                   |
| discountPercentage     | number   | Percentage of discount applied  |
| rating                 | number   | Product rating (1-5)            |
| stock                  | integer  | Available stock                 |
| tags                   | array    | List of product tags            |
| brand                  | string   | Product brand                   |
| sku                    | string   | Internal product SKU            |
| weight                 | number   | Product weight (grams)          |
| dimensions             | object   | Width, height, depth            |
| reviews                | array    | List of customer reviews        |
| minimumOrderQuantity   | integer  | Minimum purchase quantity       |

---

## Example Error Response (404 - Not Found)

If you request a product that does not exist:

## Request
GET https://dummyjson.com/products/99999

## Response
```json
{
    "message": "Product with id '99999' not found"
}



