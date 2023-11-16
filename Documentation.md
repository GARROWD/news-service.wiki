
# Documentation

## Introduction

This documentation was generated using Swagger. You can also access it via `/docs/swagger-ui/index.html`

## Table of Contents

1. [**Get All News**](#get-all-news)
2. [**Create News**](#create-news)
3. [**Edit News**](#edit-news)
4. [**Delete News**](#delete-news)

## 1. Get All News

### **Endpoint:** `/`

- **Method:** `GET`

#### Parameters

- **Query Parameters:**
  - `header` (optional): String, default: ""
  - `topic` (optional): String, default: ""
  - `page` (optional): Integer (int32), default: 0
  - `size` (optional): Integer (int32), default: 20

#### Responses

- **200 OK:**
  - **Schema:** [PageNews](#pagenews)

- **400 Bad Request:**
  - **Schema:**
    - Array of [GenericMessage](#genericmessage) (if validation errors)
    - [GenericMessage](#genericmessage) (if other errors)

- **404 Not Found:**
  - **Schema:** [GenericMessageTimestamp](#genericmessagetimestamp)

- **405 Method Not Allowed:**
  - **Schema:** [GenericMessage](#genericmessage)

- **500 Internal Server Error:**
  - **Schema:** [GenericMessageTimestamp](#genericmessagetimestamp)



## 2. Create News

### **Endpoint:** `/admin/create`

- **Method:** `POST`

#### Request Body

- **Schema:** [NewsPayloadCreate](#newspayloadcreate)

#### Responses

- **200 OK:**
  - **Schema:** [NewsPayloadRequest](#newspayloadrequest)

- **400 Bad Request:**
  - **Schema:**
    - Array of [GenericMessage](#genericmessage) (if validation errors)
    - [GenericMessage](#genericmessage) (if other errors)

- **404 Not Found:**
  - **Schema:** [GenericMessageTimestamp](#genericmessagetimestamp)

- **405 Method Not Allowed:**
  - **Schema:** [GenericMessage](#genericmessage)

- **500 Internal Server Error:**
  - **Schema:** [GenericMessageTimestamp](#genericmessagetimestamp)

## 3. Edit News

### **Endpoint:** `/admin/{id}/edit`

- **Method:** `PUT`

#### Parameters

- **Path Parameters:**
  - `id` (required): News ID (string)

#### Request Body

- **Schema:** [NewsPayloadUpdate](#newspayloadupdate)

#### Responses

- **200 OK:**
  - **Schema:** [NewsPayloadRequest](#newspayloadrequest)

- **400 Bad Request:**
  - **Schema:**
    - Array of [GenericMessage](#genericmessage) (if validation errors)
    - [GenericMessage](#genericmessage) (if other errors)

- **404 Not Found:**
  - **Schema:** [GenericMessageTimestamp](#genericmessagetimestamp)

- **405 Method Not Allowed:**
  - **Schema:** [GenericMessage](#genericmessage)

- **500 Internal Server Error:**
  - **Schema:** [GenericMessageTimestamp](#genericmessagetimestamp)

## 4. Delete News<a name="delete-news"></a>

### **Endpoint:** `/admin/{id}/delete`

- **Method:** `PUT`

#### Parameters

- **Path Parameters:**
  - `id` (required): News ID (string)

#### Responses

- **200 OK:**
  - No Content

- **400 Bad Request:**
  - **Schema:**
    - Array of [GenericMessage](#genericmessage) (if validation errors)
    - [GenericMessage](#genericmessage) (if other errors)

- **404 Not Found:**
  - **Schema:** [GenericMessageTimestamp](#genericmessagetimestamp)

- **405 Method Not Allowed:**
  - **Schema:** [GenericMessage](#genericmessage)

- **500 Internal Server Error:**
  - **Schema:** [GenericMessageTimestamp](#genericmessagetimestamp)

## Data Models

### GenericMessageTimestamp

- **Properties:**
  - `message` (string)
  - `timeStamp` (string, format: date-time)
  - `details` (string)

### GenericMessage

- **Properties:**
  - `message` (string)
  - `details` (string)

### NewsPayloadUpdate

- **Properties:**
  - `imgUrl` (string)
  - `type` (string, enum: HORIZONTAL, VERTICAL)
  - `topic` (string)
  - `header` (string)
  - `subtitle` (string)
  - `text` (string)

### NewsPayloadRequest

- **Properties:**
  - `id` (string)
  - `date` (string, format: date-time)
  - `imgUrl` (string)
  - `type` (string, enum: HORIZONTAL, VERTICAL)
  - `topic` (string)
  - `header` (string)
  - `subtitle` (string)
  - `text` (string)

### NewsPayloadCreate

- **Properties:**
  - `imgUrl` (string)
  - `type` (string, enum: HORIZONTAL, VERTICAL)
  - `topic` (string, maxLength: 200, minLength: 0)
  - `header` (string, maxLength: 200, minLength: 0)
  - `subtitle` (string, maxLength: 400, minLength: 0)
  - `text` (string)

### News

- **Properties:**
  - `id` (string)
  - `date` (string, format: date-time)
  - `imgUrl` (string)
  - `type` (string, enum: HORIZONTAL, VERTICAL)
  - `topic` (string)
  - `header` (string)
  - `subtitle` (string)
  - `text` (string)

### PageNews

- **Properties:**
  - `totalElements` (integer, format: int64)
  - `totalPages` (integer, format: int32)
  - `size` (integer, format: int32)
  - `content` (array of [News](#news))
  - `number` (integer, format: int32)
  - `sort` ([SortObject](#sortobject))
  - `first` (boolean)
  - `last` (boolean)
  - `numberOfElements` (integer, format: int32)
  - `pageable` ([PageableObject](#pageableobject))
  - `empty` (boolean)

### PageableObject

- **Properties:**
  - `offset` (integer, format: int64)
  - `sort` ([SortObject](#sortobject))
  - `pageSize` (integer, format: int32)
  - `pageNumber` (integer, format: int32)
  - `paged` (boolean)
  - `unpaged` (boolean)

### SortObject

- **Properties:**
  - `empty` (boolean)
  - `sorted` (boolean)
  - `unsorted` (boolean)

---