# Abundance Movement API - Postman Collection

A comprehensive Postman collection for testing the Abundance Movement platform API - a wellness and spiritual experiences booking platform.

## Table of Contents

- [Overview](#overview)
- [Getting Started](#getting-started)
- [Collection Structure](#collection-structure)
- [Environment Setup](#environment-setup)
- [Authentication](#authentication)
- [API Endpoints](#api-endpoints)
- [Test Scripts](#test-scripts)
- [Usage Guide](#usage-guide)

## Overview

**Base URL:** `https://api-abundance.safle.com`

The Abundance Movement API enables:
- User authentication via Email OTP and Google OAuth
- User profile management with interests and quiz responses
- Discovery and search of wellness experiences
- Booking management with status tracking
- Rewards system with points
- Admin operations for experience management
- Webhook integration for external booking systems

## Getting Started

### Prerequisites

1. [Postman](https://www.postman.com/downloads/) installed
2. Access to the Abundance Movement API

### Import Files

1. **Import Collection:**
   - Open Postman
   - Click "Import" button
   - Select `abundance-movement-api.postman_collection.json`

2. **Import Environment:**
   - Click "Import" button
   - Select `abundance-movement-api.postman_environment.json`
   - Select the "Abundance Movement API" environment from the dropdown

## Collection Structure

```
Abundance Movement API/
├── 1. Authentication/
│   ├── Send OTP
│   ├── Verify OTP
│   ├── Google OAuth Login
│   └── Get Current User
├── 2. User Profile/
│   ├── Get Profile
│   ├── Update Profile
│   ├── Update Profile - Name Only
│   └── Update Profile - Quiz Responses
├── 3. Experiences/
│   ├── List Experiences
│   ├── List Experiences - By City
│   ├── List Experiences - By Category
│   ├── List Experiences - Featured Only
│   ├── List Experiences - Search
│   ├── List Experiences - Combined Filters
│   └── Get Experience by ID
├── 4. Bookings/
│   ├── Create Booking
│   ├── List User Bookings
│   ├── List Bookings - By Status
│   ├── Get Booking by ID
│   └── Cancel Booking
├── 5. Rewards/
│   └── Get Reward Points
├── 6. Admin/
│   ├── List All Experiences (Admin)
│   ├── Create Experience (Admin)
│   ├── Create Experience - Minimal (Admin)
│   ├── Update Experience (Admin)
│   ├── Soft Delete Experience (Admin)
│   └── Reactivate Experience (Admin)
├── 7. Webhooks/
│   ├── Booking Webhook - Body Reference
│   ├── Booking Webhook - Header Reference
│   ├── Booking Webhook - Cancelled
│   ├── Booking Webhook - Success Status
│   ├── Booking Webhook - With Provider
│   └── Booking Status Update Webhook
└── 8. Health Check/
    ├── Health Check
    └── Root Health Check
```

## Environment Setup

### Environment Variables

| Variable | Description | Type | Default |
|----------|-------------|------|---------|
| `baseUrl` | API base URL | default | `https://api-abundance.safle.com` |
| `authToken` | User JWT token | secret | (auto-populated) |
| `adminToken` | Admin JWT token | secret | (manual) |
| `userId` | Current user's ID | default | (auto-populated) |
| `experienceId` | Test experience ID | default | (auto-populated) |
| `bookingId` | Test booking ID | default | (auto-populated) |
| `testEmail` | Test user email | default | `testuser@test.com` |
| `adminEmail` | Admin email | default | `admin@abundance.com` |
| `otpCode` | OTP code for verification | default | (manual) |
| `googleIdToken` | Google OAuth ID token | secret | (manual) |
| `bookingRef` | External booking reference | default | (auto-populated) |
| `webhookSecret` | Webhook secret key | secret | (manual) |

### Auto-populated Variables

These variables are automatically set by test scripts:
- `authToken` - Set after successful OTP verification or Google login
- `userId` - Set after authentication
- `experienceId` - Set after listing experiences
- `bookingId` - Set after creating a booking
- `bookingRef` - Set after creating a booking

## Authentication

### Email OTP Flow

1. **Send OTP:**
   ```
   POST /api/auth/otp/send
   Body: { "email": "user@example.com" }
   ```

2. **Verify OTP:**
   ```
   POST /api/auth/otp/verify
   Body: { "email": "user@example.com", "code": "123456" }
   ```
   - Returns JWT token (auto-saved to `authToken`)
   - Returns `isNewUser` flag

### Google OAuth Flow

```
POST /api/auth/google
Body: { "idToken": "<google_id_token>" }
```

### Using Authentication

- Collection-level auth uses `{{authToken}}`
- Admin endpoints use `{{adminToken}}`
- Public endpoints (experiences list, health check) use no auth

## API Endpoints

### Authentication

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/otp/send` | None | Send OTP to email |
| POST | `/api/auth/otp/verify` | None | Verify OTP and get token |
| POST | `/api/auth/google` | None | Login with Google |
| GET | `/api/auth/me` | Bearer | Get current user |

### User Profile

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/users/profile` | Bearer | Get user profile |
| PUT | `/api/users/profile/update` | Bearer | Update profile |

### Experiences

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/experiences` | None | List experiences |
| GET | `/api/experiences/:id` | None | Get experience by ID |

**Query Parameters:**
- `city` - Filter by city (Mumbai, Delhi, etc.)
- `category` - Filter by category
- `interests` - Comma-separated interests
- `search` - Search in title/description
- `featured` - true/false
- `page` - Page number
- `limit` - Items per page

### Bookings

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/bookings` | Bearer | Create booking |
| GET | `/api/bookings` | Bearer | List user bookings |
| GET | `/api/bookings/:id` | Bearer | Get booking by ID |
| DELETE | `/api/bookings/:id` | Bearer | Cancel booking |

### Rewards

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/rewards/points` | Bearer | Get user points |

**Points System:**
- Profile completion: 10 points
- Quiz completion: 5 points
- Each booking: 20 points

### Admin

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/admin/experiences` | Admin | List all experiences |
| POST | `/api/admin/experiences` | Admin | Create experience |
| PUT | `/api/admin/experiences/:id` | Admin | Update experience |
| DELETE | `/api/admin/experiences/:id` | Admin | Soft delete experience |

### Webhooks

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/webhooks/booking` | None | Booking status webhook |
| POST | `/api/webhooks/booking-status` | None | Alternative webhook |

**Webhook Reference Fields:**
- Body: `booking_ref`, `reference`, or `externalRef`
- Header: `X-Booking-Ref`

**Status Mappings:**
- `confirmed`, `success`, `completed` → CONFIRMED
- `cancelled`, `failed`, `canceled` → CANCELLED

### Health Check

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/health` | None | Health check |
| GET | `/health` | None | Root health check |

## Test Scripts

### Included Test Cases

Each request includes comprehensive test scripts covering:

1. **Status Code Validation**
   ```javascript
   pm.test("Status code is 200", function () {
       pm.response.to.have.status(200);
   });
   ```

2. **Response Structure Validation**
   ```javascript
   pm.test("Response has required fields", function () {
       const jsonData = pm.response.json();
       pm.expect(jsonData).to.have.property("id");
       pm.expect(jsonData).to.have.property("email");
   });
   ```

3. **JWT Token Validation**
   ```javascript
   pm.test("Token is valid JWT format", function () {
       const jsonData = pm.response.json();
       const jwtRegex = /^[A-Za-z0-9-_]+\.[A-Za-z0-9-_]+\.[A-Za-z0-9-_]+$/;
       pm.expect(jsonData.token).to.match(jwtRegex);
   });
   ```

4. **UUID Validation**
   ```javascript
   pm.test("ID is valid UUID", function () {
       const uuidRegex = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;
       pm.expect(jsonData.id).to.match(uuidRegex);
   });
   ```

5. **Auto-save Environment Variables**
   ```javascript
   if (pm.response.code === 200) {
       const jsonData = pm.response.json();
       pm.environment.set("authToken", jsonData.token);
   }
   ```

## Usage Guide

### Typical User Flow

1. **Authenticate:**
   - Run "Send OTP" with your email
   - Enter received OTP code in environment variable `otpCode`
   - Run "Verify OTP" (token is auto-saved)

2. **Setup Profile:**
   - Run "Update Profile" to complete profile
   - Run "Update Profile - Quiz Responses" to complete quiz

3. **Browse Experiences:**
   - Run "List Experiences" to see available experiences
   - Use filters to narrow down results
   - Run "Get Experience by ID" for details

4. **Make Booking:**
   - Run "Create Booking" with selected experience
   - View booking with "Get Booking by ID"
   - Check rewards with "Get Reward Points"

### Admin Flow

1. **Set Admin Token:**
   - Authenticate with admin email
   - Copy token to `adminToken` environment variable

2. **Manage Experiences:**
   - Create new experiences
   - Update existing experiences
   - Soft delete (deactivate) experiences
   - Reactivate experiences

### Running Collection Tests

1. Open Collection Runner in Postman
2. Select "Abundance Movement API" collection
3. Select environment
4. Configure iterations and delay
5. Click "Run"

## Valid Data Reference

### Cities
Mumbai, Delhi, Bangalore, Chennai, Kolkata, Hyderabad, Pune, Jaipur, Goa, Ahmedabad, Kochi, Rishikesh, Varanasi, Lucknow, Chandigarh

### Categories
Retreat, Meditation, Sound Healing, Astrology, Tarot, Mental Health, Bhajan Rave, Conscious Club

### Interests
meditation, yoga, astrology, tarot, sound-healing, mental-health, spirituality, wellness, conscious-living, breathwork, mindfulness, healing, self-discovery

### Booking Statuses
PENDING, CONFIRMED, CANCELLED

## Error Responses

| Status Code | Description |
|-------------|-------------|
| 200 | Success |
| 201 | Created |
| 400 | Bad Request - Validation error |
| 401 | Unauthorized - Invalid/missing token |
| 403 | Forbidden - Insufficient permissions |
| 404 | Not Found - Resource not found |
| 500 | Internal Server Error |

## Files

| File | Description |
|------|-------------|
| `abundance-movement-api.postman_collection.json` | Postman collection |
| `abundance-movement-api.postman_environment.json` | Postman environment |
| `POSTMAN_COLLECTION_README.md` | This documentation |

## Version

- **Collection Version:** 1.0
- **API Base URL:** https://api-abundance.safle.com
- **Created:** December 2024

---

For additional support or issues, please refer to the API documentation or contact the development team.
