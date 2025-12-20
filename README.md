# Abundance Movement API - Postman Collection

A comprehensive Postman collection for the Abundance Movement platform API - a wellness and spiritual experiences booking platform.

## Quick Start

1. Import `abundance-movement-api.postman_collection.json` into Postman
2. Import `abundance-movement-api.postman_environment.json` as environment
3. Select "Abundance Movement API" environment
4. Start testing!

## Files

| File | Description |
|------|-------------|
| `abundance-movement-api.postman_collection.json` | Complete Postman collection with 35 requests |
| `abundance-movement-api.postman_environment.json` | Environment variables |
| `POSTMAN_COLLECTION_README.md` | Detailed documentation |

## Collection Overview

**Base URL:** `https://api-abundance.safle.com`

### Folders & Requests

| Folder | Requests | Description |
|--------|----------|-------------|
| 1. Authentication | 4 | OTP send/verify, Google OAuth, Get current user |
| 2. User Profile | 4 | Get/update profile, quiz responses |
| 3. Experiences | 7 | List, filter, search experiences |
| 4. Bookings | 5 | Create, list, get, cancel bookings |
| 5. Rewards | 1 | Get reward points |
| 6. Admin | 6 | CRUD operations for experiences |
| 7. Webhooks | 6 | Booking status webhooks |
| 8. Health Check | 2 | API health endpoints |

### Features

- **35 API requests** organized into 8 folders
- **38 example responses** for success and error cases
- **Pre-request scripts** for dynamic data
- **Test scripts** for response validation
- **Auto-populated environment variables**
- **JWT token validation**
- **UUID format validation**

## Authentication

### Email OTP Flow
```
1. POST /api/auth/otp/send → Send OTP to email
2. POST /api/auth/otp/verify → Verify OTP, get JWT token
```

### Google OAuth
```
POST /api/auth/google → Login with Google ID token
```

## Environment Variables

| Variable | Description |
|----------|-------------|
| `baseUrl` | API base URL |
| `authToken` | User JWT token (auto-populated) |
| `adminToken` | Admin JWT token |
| `testEmail` | Test user email |
| `otpCode` | OTP code for verification |
| `experienceId` | Experience ID (auto-populated) |
| `bookingId` | Booking ID (auto-populated) |
| `bookingRef` | External booking reference (auto-populated) |

## Documentation

See [POSTMAN_COLLECTION_README.md](./POSTMAN_COLLECTION_README.md) for complete documentation including:
- Detailed API endpoint reference
- Test script examples
- Usage guide for user and admin flows
- Valid data reference (cities, categories, interests)
- Error response codes

## Test Coverage

Based on QA Test Cases including:
- AUTH-OTP-001 to AUTH-OTP-013 (OTP Send)
- AUTH-VER-001 to AUTH-VER-015 (OTP Verify)
- AUTH-GOO-001 to AUTH-GOO-009 (Google OAuth)
- PROF-001 to PROF-024 (Profile Management)
- EXP-001 to EXP-025 (Experiences)
- BOOK-001 to BOOK-027 (Bookings)
- REW-001 to REW-007 (Rewards)
- ADMIN-001 to ADMIN-030 (Admin Operations)
- WH-001 to WH-024 (Webhooks)
- HEALTH-001 to HEALTH-005 (Health Check)