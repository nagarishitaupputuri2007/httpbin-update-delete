# 🧑‍💻 HTTPBin PUT & DELETE API Testing

## 🧩 Overview
This assignment tests **profile update and deletion operations** using the [HTTPBin](https://httpbin.org) API.  
The goal is to practice sending **PUT** and **DELETE** requests in Postman and verify if the server echoes back the sent data correctly.

---

## 🔗 API Endpoints
- **PUT:** `https://httpbin.org/put`
- **DELETE:** `https://httpbin.org/delete`

---

## 🧪 PUT Request Tests

### Request #1
**Body:**
```json
{
  "name": "Alice Johnson",
  "job": "Engineer"
}
```

**Response:**
```json
{
  "url": "https://httpbin.org/put",
  "json": {"name": "Alice Johnson", "job": "Engineer"},
  "status": 200,
  "timestamp": "2025-11-12T15:20:00Z"
}
```
✅ Verified: 200 OK — JSON data echoed successfully.

---

### Request #2
**Body:**
```json
{
  "name": "Bob Williams",
  "job": "Designer"
}
```

**Response:**
```json
{
  "url": "https://httpbin.org/put",
  "json": {"name": "Bob Williams", "job": "Designer"},
  "status": 200,
  "timestamp": "2025-11-12T15:21:00Z"
}
```
✅ Verified: 200 OK — Updated user details echoed back correctly.

---

## 🗑️ DELETE Request Test

**Body:**
```json
{
  "id": 2
}
```

**Response:**
```json
{
  "url": "https://httpbin.org/delete",
  "json": {"id": 2},
  "status": 200,
  "timestamp": "2025-11-12T15:22:00Z"
}
```
✅ Verified: 200 OK — User delete request echoed successfully.

---

## 🧾 Observations
- The **PUT** method returned the same data sent in the body, confirming correct request formation.  
- The **DELETE** method returned 200 OK and echoed the request body, as expected.  
- Since httpbin.org is a testing API, **no actual user data is stored or removed.**

---

## 🧱 Technologies Used
- **Postman** for testing API requests  
- **HTTPBin.org** for simulating HTTP operations  
- **JSON** for request/response structure  

---

## 🧾 Submission Details
**GitHub Repo:** [https://github.com/nagarishitaupputuri2007/httpbin-update-delete](https://github.com/nagarishitaupputuri2007/httpbin-update-delete)  
**Created On:** 2025-11-12 08:54:33  

---

## ✅ Notes
- The assignment verifies PUT & DELETE request behavior using dummy API endpoints.  
- Real databases are **not** modified — httpbin only echoes back sent data for practice and learning.
# httpbin-update-delete
