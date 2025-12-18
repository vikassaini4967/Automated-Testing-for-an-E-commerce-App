# QA Test Cases - Abundance Movement Platform

## Google Sheet Import Instructions
Copy each table section below into Google Sheets. Use "Data > Split text to columns" with "|" as delimiter.

---

## 1. AUTHENTICATION TEST CASES

### 1.1 Email OTP - Send OTP

| Test Case ID | Module | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Type |
|--------------|--------|---------------|---------------|------------|-----------|-----------------|----------|------|
| AUTH-OTP-001 | OTP Send | Send OTP to valid new email | None | 1. POST /api/auth/otp/send with valid email | `{"email": "newuser@test.com"}` | 200 OK, `{"message": "OTP sent"}` | High | Positive |
| AUTH-OTP-002 | OTP Send | Send OTP to existing user email | User exists with email | 1. POST /api/auth/otp/send with existing email | `{"email": "existing@test.com"}` | 200 OK, `{"message": "OTP sent"}` | High | Positive |
| AUTH-OTP-003 | OTP Send | Send OTP with invalid email format | None | 1. POST /api/auth/otp/send with invalid email | `{"email": "invalid-email"}` | 400 Bad Request, validation error | High | Negative |
| AUTH-OTP-004 | OTP Send | Send OTP with empty email | None | 1. POST /api/auth/otp/send with empty email | `{"email": ""}` | 400 Bad Request, email required | High | Negative |
| AUTH-OTP-005 | OTP Send | Send OTP without email field | None | 1. POST /api/auth/otp/send without email | `{}` | 400 Bad Request, email required | Medium | Negative |
| AUTH-OTP-006 | OTP Send | Send OTP with null email | None | 1. POST /api/auth/otp/send with null | `{"email": null}` | 400 Bad Request, validation error | Medium | Edge Case |
| AUTH-OTP-007 | OTP Send | Send multiple OTPs to same email | Previous OTP exists | 1. Send first OTP 2. Send second OTP | `{"email": "user@test.com"}` (twice) | 200 OK, previous OTP invalidated | High | Edge Case |
| AUTH-OTP-008 | OTP Send | Send OTP with uppercase email | None | 1. POST /api/auth/otp/send with uppercase | `{"email": "USER@TEST.COM"}` | 200 OK, email normalized to lowercase | Medium | Edge Case |
| AUTH-OTP-009 | OTP Send | Send OTP with whitespace in email | None | 1. POST /api/auth/otp/send with spaces | `{"email": " user@test.com "}` | 200 OK (trimmed) or 400 (validation) | Medium | Edge Case |
| AUTH-OTP-010 | OTP Send | Send OTP with special characters | None | 1. POST /api/auth/otp/send | `{"email": "user+tag@test.com"}` | 200 OK, valid email format | Low | Edge Case |
| AUTH-OTP-011 | OTP Send | Send OTP with very long email | None | 1. POST /api/auth/otp/send | `{"email": "a{255}@test.com"}` | 400 Bad Request, email too long | Low | Edge Case |
| AUTH-OTP-012 | OTP Send | Send OTP with SQL injection attempt | None | 1. POST /api/auth/otp/send | `{"email": "'; DROP TABLE users;--@test.com"}` | 400 Bad Request, invalid email | Medium | Security |
| AUTH-OTP-013 | OTP Send | Send OTP with XSS attempt | None | 1. POST /api/auth/otp/send | `{"email": "<script>alert(1)</script>@test.com"}` | 400 Bad Request, invalid email | Medium | Security |

### 1.2 Email OTP - Verify OTP

| Test Case ID | Module | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Type |
|--------------|--------|---------------|---------------|------------|-----------|-----------------|----------|------|
| AUTH-VER-001 | OTP Verify | Verify valid OTP for new user | OTP sent to new email | 1. Send OTP 2. POST /api/auth/otp/verify | `{"email": "newuser@test.com", "code": "123456"}` | 200 OK, `{user, token, isNewUser: true}` | High | Positive |
| AUTH-VER-002 | OTP Verify | Verify valid OTP for existing user | User exists, OTP sent | 1. Send OTP 2. POST /api/auth/otp/verify | `{"email": "existing@test.com", "code": "654321"}` | 200 OK, `{user, token, isNewUser: false}` | High | Positive |
| AUTH-VER-003 | OTP Verify | Verify invalid OTP code | OTP sent | 1. Send OTP 2. Verify with wrong code | `{"email": "user@test.com", "code": "000000"}` | 401 Unauthorized, invalid OTP | High | Negative |
| AUTH-VER-004 | OTP Verify | Verify expired OTP (after 10 min) | OTP sent >10 min ago | 1. Send OTP 2. Wait 10+ min 3. Verify | `{"email": "user@test.com", "code": "123456"}` | 401 Unauthorized, OTP expired | High | Negative |
| AUTH-VER-005 | OTP Verify | Verify OTP without sending first | No OTP sent | 1. POST /api/auth/otp/verify directly | `{"email": "noopt@test.com", "code": "123456"}` | 401 Unauthorized, no OTP found | High | Negative |
| AUTH-VER-006 | OTP Verify | Verify OTP with empty code | OTP sent | 1. Send OTP 2. Verify with empty code | `{"email": "user@test.com", "code": ""}` | 400 Bad Request, code required | High | Negative |
| AUTH-VER-007 | OTP Verify | Verify OTP with missing email | OTP sent | 1. Send OTP 2. Verify without email | `{"code": "123456"}` | 400 Bad Request, email required | High | Negative |
| AUTH-VER-008 | OTP Verify | Verify OTP with missing code | OTP sent | 1. Send OTP 2. Verify without code | `{"email": "user@test.com"}` | 400 Bad Request, code required | High | Negative |
| AUTH-VER-009 | OTP Verify | Verify same OTP twice | OTP sent and verified | 1. Send OTP 2. Verify 3. Verify again | `{"email": "user@test.com", "code": "123456"}` | Second verify: 401 Unauthorized, OTP already used | High | Edge Case |
| AUTH-VER-010 | OTP Verify | Verify OTP with non-6-digit code | OTP sent | 1. Send OTP 2. Verify with short code | `{"email": "user@test.com", "code": "123"}` | 400 Bad Request, invalid code format | Medium | Edge Case |
| AUTH-VER-011 | OTP Verify | Verify OTP with alphabetic code | OTP sent | 1. Send OTP 2. Verify with letters | `{"email": "user@test.com", "code": "abcdef"}` | 400 Bad Request, invalid code format | Medium | Edge Case |
| AUTH-VER-012 | OTP Verify | Verify OTP with case mismatch email | OTP sent to lowercase | 1. Send to lowercase 2. Verify with uppercase | `{"email": "USER@TEST.COM", "code": "123456"}` | 200 OK, case-insensitive match | Medium | Edge Case |
| AUTH-VER-013 | OTP Verify | Verify old OTP after new one sent | Two OTPs sent | 1. Send OTP1 2. Send OTP2 3. Verify OTP1 | First OTP code | 401 Unauthorized, OTP invalidated | High | Edge Case |
| AUTH-VER-014 | OTP Verify | JWT token format validation | OTP verified | 1. Verify OTP 2. Check token format | Valid OTP data | Token is valid JWT, contains userId | High | Positive |
| AUTH-VER-015 | OTP Verify | Verify OTP at exactly 10 minutes | OTP sent exactly 10 min ago | 1. Send OTP 2. Verify at 10 min mark | Valid OTP data | Boundary test - verify behavior | Low | Edge Case |

### 1.3 Google OAuth

| Test Case ID | Module | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Type |
|--------------|--------|---------------|---------------|------------|-----------|-----------------|----------|------|
| AUTH-GOO-001 | Google OAuth | Login with valid Google token (new user) | Valid Google account | 1. POST /api/auth/google with valid idToken | `{"idToken": "valid_google_token"}` | 200 OK, `{user, token, isNewUser: true}` | High | Positive |
| AUTH-GOO-002 | Google OAuth | Login with valid Google token (existing user) | User exists with Google | 1. POST /api/auth/google | `{"idToken": "valid_google_token"}` | 200 OK, `{user, token, isNewUser: false}` | High | Positive |
| AUTH-GOO-003 | Google OAuth | Link Google to existing email account | User exists via OTP | 1. Login via OTP 2. Login via Google (same email) | `{"idToken": "token_for_existing_email"}` | 200 OK, accounts linked | High | Positive |
| AUTH-GOO-004 | Google OAuth | Login with invalid Google token | None | 1. POST /api/auth/google with invalid token | `{"idToken": "invalid_token_12345"}` | 401 Unauthorized, invalid token | High | Negative |
| AUTH-GOO-005 | Google OAuth | Login with expired Google token | None | 1. POST /api/auth/google with expired token | `{"idToken": "expired_google_token"}` | 401 Unauthorized, token expired | High | Negative |
| AUTH-GOO-006 | Google OAuth | Login without idToken | None | 1. POST /api/auth/google without token | `{}` | 400 Bad Request, idToken required | High | Negative |
| AUTH-GOO-007 | Google OAuth | Login with empty idToken | None | 1. POST /api/auth/google with empty | `{"idToken": ""}` | 400 Bad Request, idToken required | Medium | Negative |
| AUTH-GOO-008 | Google OAuth | Login with null idToken | None | 1. POST /api/auth/google with null | `{"idToken": null}` | 400 Bad Request, idToken required | Medium | Edge Case |
| AUTH-GOO-009 | Google OAuth | Login with malformed token | None | 1. POST /api/auth/google | `{"idToken": "not.a.jwt.token"}` | 401 Unauthorized, invalid token | Medium | Edge Case |

### 1.4 Get Current User (Me)

| Test Case ID | Module | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Type |
|--------------|--------|---------------|---------------|------------|-----------|-----------------|----------|------|
| AUTH-ME-001 | Auth Me | Get user with valid token | User authenticated | 1. GET /api/auth/me with Bearer token | Header: `Authorization: Bearer valid_jwt` | 200 OK, `{user}` with all fields | High | Positive |
| AUTH-ME-002 | Auth Me | Get user without token | None | 1. GET /api/auth/me without header | No auth header | 401 Unauthorized | High | Negative |
| AUTH-ME-003 | Auth Me | Get user with invalid token | None | 1. GET /api/auth/me with invalid token | Header: `Authorization: Bearer invalid123` | 401 Unauthorized, invalid token | High | Negative |
| AUTH-ME-004 | Auth Me | Get user with expired token | Token expired | 1. GET /api/auth/me with expired token | Header: `Authorization: Bearer expired_jwt` | 401 Unauthorized, token expired | High | Negative |
| AUTH-ME-005 | Auth Me | Get user with malformed auth header | None | 1. GET /api/auth/me with wrong format | Header: `Authorization: invalid_jwt` | 401 Unauthorized, invalid format | Medium | Edge Case |
| AUTH-ME-006 | Auth Me | Get user with Bearer typo | None | 1. GET /api/auth/me | Header: `Authorization: Berer valid_jwt` | 401 Unauthorized | Medium | Edge Case |
| AUTH-ME-007 | Auth Me | Get user after profile update | User updated profile | 1. Update profile 2. GET /api/auth/me | Valid token | 200 OK, reflects updated data | High | Positive |
| AUTH-ME-008 | Auth Me | Get deleted user | User deleted from DB | 1. GET /api/auth/me (user deleted) | Token for deleted user | 401/404, user not found | Medium | Edge Case |

---

## 2. USER PROFILE TEST CASES

### 2.1 Get Profile

| Test Case ID | Module | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Type |
|--------------|--------|---------------|---------------|------------|-----------|-----------------|----------|------|
| PROF-GET-001 | Get Profile | Get complete profile | User with full profile | 1. GET /api/users/profile | Bearer token | 200 OK, all fields present | High | Positive |
| PROF-GET-002 | Get Profile | Get new user profile | Newly created user | 1. GET /api/users/profile | Bearer token (new user) | 200 OK, minimal data, nulls for optional | High | Positive |
| PROF-GET-003 | Get Profile | Get profile without auth | None | 1. GET /api/users/profile | No token | 401 Unauthorized | High | Negative |
| PROF-GET-004 | Get Profile | Verify profile fields structure | User exists | 1. GET /api/users/profile 2. Check all fields | Bearer token | Fields: id, email, name, city, interests[], quizResponses, isProfileComplete, rewardPoints | High | Positive |

### 2.2 Update Profile

| Test Case ID | Module | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Type |
|--------------|--------|---------------|---------------|------------|-----------|-----------------|----------|------|
| PROF-UPD-001 | Update Profile | Update name only | User exists | 1. PUT /api/users/profile with name | `{"name": "John Doe"}` | 200 OK, name updated, other fields unchanged | High | Positive |
| PROF-UPD-002 | Update Profile | Update city only | User exists | 1. PUT /api/users/profile with city | `{"city": "Mumbai"}` | 200 OK, city updated | High | Positive |
| PROF-UPD-003 | Update Profile | Update interests array | User exists | 1. PUT /api/users/profile with interests | `{"interests": ["meditation", "yoga", "astrology"]}` | 200 OK, interests array updated | High | Positive |
| PROF-UPD-004 | Update Profile | Update quiz responses | User exists | 1. PUT /api/users/profile with quiz | `{"quizResponses": {"q1": "a", "q2": "b"}}` | 200 OK, quiz responses saved | High | Positive |
| PROF-UPD-005 | Update Profile | Update all fields at once | User exists | 1. PUT /api/users/profile with all fields | `{"name": "Jane", "city": "Delhi", "interests": ["tarot"], "quizResponses": {"q1": "c"}}` | 200 OK, all fields updated | High | Positive |
| PROF-UPD-006 | Update Profile | Empty update body | User exists | 1. PUT /api/users/profile with empty | `{}` | 400 Bad Request, no fields provided | High | Negative |
| PROF-UPD-007 | Update Profile | Update with invalid field | User exists | 1. PUT /api/users/profile | `{"invalidField": "value"}` | Field ignored or 400 Bad Request | Medium | Negative |
| PROF-UPD-008 | Update Profile | Update without auth | None | 1. PUT /api/users/profile | No token, `{"name": "Test"}` | 401 Unauthorized | High | Negative |
| PROF-UPD-009 | Update Profile | Update with empty name | User exists | 1. PUT /api/users/profile | `{"name": ""}` | 400 Bad Request, name cannot be empty | Medium | Negative |
| PROF-UPD-010 | Update Profile | Update with very long name | User exists | 1. PUT /api/users/profile | `{"name": "a" * 500}` | 400 Bad Request, name too long | Medium | Edge Case |
| PROF-UPD-011 | Update Profile | Update interests with empty array | User has interests | 1. PUT /api/users/profile | `{"interests": []}` | 200 OK, interests cleared | Medium | Edge Case |
| PROF-UPD-012 | Update Profile | Update interests with duplicates | User exists | 1. PUT /api/users/profile | `{"interests": ["yoga", "yoga", "meditation"]}` | 200 OK, duplicates removed or accepted | Low | Edge Case |
| PROF-UPD-013 | Update Profile | Update city with invalid value | User exists | 1. PUT /api/users/profile | `{"city": "InvalidCity123"}` | Validation depends on city list | Medium | Edge Case |
| PROF-UPD-014 | Update Profile | Update with null values | User exists | 1. PUT /api/users/profile | `{"name": null}` | Field cleared or 400 Bad Request | Medium | Edge Case |
| PROF-UPD-015 | Update Profile | Update with special characters | User exists | 1. PUT /api/users/profile | `{"name": "José María O'Brien"}` | 200 OK, special chars supported | Medium | Edge Case |
| PROF-UPD-016 | Update Profile | Update with emoji in name | User exists | 1. PUT /api/users/profile | `{"name": "John 🧘‍♂️ Doe"}` | 200 OK or 400 (depends on validation) | Low | Edge Case |
| PROF-UPD-017 | Update Profile | Update with SQL injection in name | User exists | 1. PUT /api/users/profile | `{"name": "'; DROP TABLE users;--"}` | 200 OK (escaped) or 400 | Medium | Security |
| PROF-UPD-018 | Update Profile | Concurrent profile updates | User exists | 1. Send two updates simultaneously | Two different updates | Both processed correctly, no data loss | Low | Edge Case |
| PROF-UPD-019 | Update Profile | Update preserves unmodified fields | User has full profile | 1. Update only name 2. Get profile | `{"name": "New Name"}` | Other fields (city, interests) unchanged | High | Positive |

### 2.3 Complete Setup

| Test Case ID | Module | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Type |
|--------------|--------|---------------|---------------|------------|-----------|-----------------|----------|------|
| PROF-CMP-001 | Complete Setup | Complete setup without quiz | Profile filled, no quiz | 1. POST /api/users/complete-setup | Bearer token | 200 OK, +10 points, isProfileComplete: true | High | Positive |
| PROF-CMP-002 | Complete Setup | Complete setup with quiz | Profile + quiz filled | 1. POST /api/users/complete-setup | Bearer token | 200 OK, +15 points (10+5), isProfileComplete: true | High | Positive |
| PROF-CMP-003 | Complete Setup | Complete setup twice | Already completed | 1. Complete setup 2. Complete again | Bearer token | Second call: no additional points or error | High | Edge Case |
| PROF-CMP-004 | Complete Setup | Complete setup without auth | None | 1. POST /api/users/complete-setup | No token | 401 Unauthorized | High | Negative |
| PROF-CMP-005 | Complete Setup | Complete setup with empty profile | New user, no profile data | 1. POST /api/users/complete-setup | Bearer token (new user) | 200 OK or 400 (depends on validation) | Medium | Edge Case |
| PROF-CMP-006 | Complete Setup | Verify points in rewards after setup | Setup completed | 1. Complete setup 2. GET /api/rewards | Bearer token | Rewards reflect correct points | High | Positive |
| PROF-CMP-007 | Complete Setup | Complete setup with partial quiz | Some quiz questions answered | 1. POST /api/users/complete-setup | Bearer token | Verify quiz points logic | Medium | Edge Case |

---

## 3. EXPERIENCE DISCOVERY TEST CASES

### 3.1 List Experiences

| Test Case ID | Module | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Type |
|--------------|--------|---------------|---------------|------------|-----------|-----------------|----------|------|
| EXP-LST-001 | List Experiences | List all experiences (default) | Experiences exist | 1. GET /api/experiences | Bearer token | 200 OK, experiences[], pagination | High | Positive |
| EXP-LST-002 | List Experiences | Filter by city | Experiences in Mumbai | 1. GET /api/experiences?city=Mumbai | Bearer token | 200 OK, only Mumbai experiences | High | Positive |
| EXP-LST-003 | List Experiences | Filter by city (case-insensitive) | Experiences in Mumbai | 1. GET /api/experiences?city=mumbai | Bearer token | 200 OK, Mumbai experiences (case-insensitive) | High | Positive |
| EXP-LST-004 | List Experiences | Filter by category | Meditation experiences exist | 1. GET /api/experiences?category=Meditation | Bearer token | 200 OK, only Meditation category | High | Positive |
| EXP-LST-005 | List Experiences | Filter by single interest | Experiences with yoga interest | 1. GET /api/experiences?interests=yoga | Bearer token | 200 OK, yoga-related experiences | High | Positive |
| EXP-LST-006 | List Experiences | Filter by multiple interests | Various experiences exist | 1. GET /api/experiences?interests=yoga,meditation,astrology | Bearer token | 200 OK, experiences matching any interest | High | Positive |
| EXP-LST-007 | List Experiences | Interests override category | Both filters provided | 1. GET /api/experiences?category=Retreat&interests=yoga | Bearer token | 200 OK, interests filter takes precedence | High | Edge Case |
| EXP-LST-008 | List Experiences | Search by keyword in title | Experience "Morning Yoga" exists | 1. GET /api/experiences?search=morning | Bearer token | 200 OK, includes "Morning Yoga" | High | Positive |
| EXP-LST-009 | List Experiences | Search by keyword in description | Experience with "healing" in desc | 1. GET /api/experiences?search=healing | Bearer token | 200 OK, experiences with "healing" in description | High | Positive |
| EXP-LST-010 | List Experiences | Filter featured only | Featured experiences exist | 1. GET /api/experiences?featured=true | Bearer token | 200 OK, only featured experiences | High | Positive |
| EXP-LST-011 | List Experiences | Filter non-featured | Non-featured exist | 1. GET /api/experiences?featured=false | Bearer token | 200 OK, only non-featured | Medium | Positive |
| EXP-LST-012 | List Experiences | Pagination - page 1 | >20 experiences exist | 1. GET /api/experiences?page=1&limit=10 | Bearer token | 200 OK, 10 experiences, pagination.hasNext: true | High | Positive |
| EXP-LST-013 | List Experiences | Pagination - page 2 | >20 experiences exist | 1. GET /api/experiences?page=2&limit=10 | Bearer token | 200 OK, next 10 experiences | High | Positive |
| EXP-LST-014 | List Experiences | Pagination - last page | Known total count | 1. GET /api/experiences?page=last | Bearer token | 200 OK, pagination.hasNext: false | Medium | Positive |
| EXP-LST-015 | List Experiences | Pagination - beyond last page | Limited experiences | 1. GET /api/experiences?page=999 | Bearer token | 200 OK, empty experiences[] | Medium | Edge Case |
| EXP-LST-016 | List Experiences | Limit max 50 | Many experiences | 1. GET /api/experiences?limit=100 | Bearer token | 200 OK, max 50 returned | Medium | Edge Case |
| EXP-LST-017 | List Experiences | Default limit 20 | Many experiences | 1. GET /api/experiences | Bearer token | 200 OK, 20 experiences by default | Medium | Positive |
| EXP-LST-018 | List Experiences | Ordering - featured first | Mixed experiences | 1. GET /api/experiences | Bearer token | 200 OK, featured at top, then by date | High | Positive |
| EXP-LST-019 | List Experiences | Ordering - newest first | Various dates | 1. GET /api/experiences | Bearer token | 200 OK, newest first (after featured) | High | Positive |
| EXP-LST-020 | List Experiences | Inactive not shown | Active and inactive exist | 1. GET /api/experiences | Bearer token | 200 OK, only active experiences | High | Positive |
| EXP-LST-021 | List Experiences | Combined filters | Various experiences | 1. GET /api/experiences?city=Mumbai&featured=true&search=yoga | Bearer token | 200 OK, matches all criteria | High | Positive |
| EXP-LST-022 | List Experiences | No auth | None | 1. GET /api/experiences | No token | 401 Unauthorized | High | Negative |
| EXP-LST-023 | List Experiences | Invalid city | None | 1. GET /api/experiences?city=InvalidCity | Bearer token | 200 OK, empty results or all results | Medium | Edge Case |
| EXP-LST-024 | List Experiences | Invalid category | None | 1. GET /api/experiences?category=Invalid | Bearer token | 200 OK, empty results or 400 | Medium | Edge Case |
| EXP-LST-025 | List Experiences | Empty search | None | 1. GET /api/experiences?search= | Bearer token | 200 OK, all experiences | Medium | Edge Case |
| EXP-LST-026 | List Experiences | Search with special characters | None | 1. GET /api/experiences?search=%yoga% | Bearer token | 200 OK, properly escaped | Medium | Edge Case |
| EXP-LST-027 | List Experiences | Negative page number | None | 1. GET /api/experiences?page=-1 | Bearer token | 400 Bad Request or default to 1 | Low | Edge Case |
| EXP-LST-028 | List Experiences | Zero limit | None | 1. GET /api/experiences?limit=0 | Bearer token | 400 Bad Request or default limit | Low | Edge Case |
| EXP-LST-029 | List Experiences | Non-numeric page | None | 1. GET /api/experiences?page=abc | Bearer token | 400 Bad Request or default | Low | Edge Case |
| EXP-LST-030 | List Experiences | SQL injection in search | None | 1. GET /api/experiences?search='; DROP TABLE experiences;-- | Bearer token | 200 OK, query escaped | Medium | Security |

### 3.2 Get Single Experience

| Test Case ID | Module | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Type |
|--------------|--------|---------------|---------------|------------|-----------|-----------------|----------|------|
| EXP-GET-001 | Get Experience | Get valid experience | Experience exists | 1. GET /api/experiences/:id | Bearer token, valid UUID | 200 OK, experience details | High | Positive |
| EXP-GET-002 | Get Experience | Get non-existent experience | None | 1. GET /api/experiences/:id | Bearer token, random UUID | 404 Not Found | High | Negative |
| EXP-GET-003 | Get Experience | Get inactive experience | Inactive experience | 1. GET /api/experiences/:id | Bearer token, inactive exp ID | 404 Not Found | High | Negative |
| EXP-GET-004 | Get Experience | Invalid UUID format | None | 1. GET /api/experiences/invalid-id | Bearer token | 400 Bad Request, invalid ID | Medium | Negative |
| EXP-GET-005 | Get Experience | No auth | Experience exists | 1. GET /api/experiences/:id | No token | 401 Unauthorized | High | Negative |
| EXP-GET-006 | Get Experience | Verify all fields present | Experience exists | 1. GET /api/experiences/:id 2. Verify fields | Bearer token | id, title, description, city, category, interests, price, imageUrl, hostName, startDate, endDate, featured, isActive | High | Positive |
| EXP-GET-007 | Get Experience | Empty string ID | None | 1. GET /api/experiences/ | Bearer token | 400 or routes to list | Low | Edge Case |

---

## 4. BOOKING TEST CASES

### 4.1 Create Booking

| Test Case ID | Module | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Type |
|--------------|--------|---------------|---------------|------------|-----------|-----------------|----------|------|
| BOOK-CRT-001 | Create Booking | Create booking for valid experience | Active experience exists | 1. POST /api/bookings | `{"experienceId": "valid-uuid"}` | 201 Created, booking with status PENDING | High | Positive |
| BOOK-CRT-002 | Create Booking | Booking includes experience details | Active experience | 1. POST /api/bookings 2. Check response | `{"experienceId": "valid-uuid"}` | Booking includes experience object | High | Positive |
| BOOK-CRT-003 | Create Booking | Points awarded (20) | Active experience | 1. POST /api/bookings 2. Check rewardsEarned | `{"experienceId": "valid-uuid"}` | Response includes rewardsEarned: 20 | High | Positive |
| BOOK-CRT-004 | Create Booking | External reference generated | Active experience | 1. POST /api/bookings 2. Check externalRef | `{"experienceId": "valid-uuid"}` | externalRef is valid UUID format | High | Positive |
| BOOK-CRT-005 | Create Booking | Invalid experience ID | None | 1. POST /api/bookings | `{"experienceId": "non-existent-uuid"}` | 404 Not Found, experience not found | High | Negative |
| BOOK-CRT-006 | Create Booking | Inactive experience | Inactive experience | 1. POST /api/bookings | `{"experienceId": "inactive-exp-uuid"}` | 400/404, cannot book inactive | High | Negative |
| BOOK-CRT-007 | Create Booking | Missing experienceId | None | 1. POST /api/bookings | `{}` | 400 Bad Request, experienceId required | High | Negative |
| BOOK-CRT-008 | Create Booking | Invalid experienceId format | None | 1. POST /api/bookings | `{"experienceId": "invalid-format"}` | 400 Bad Request, invalid UUID | Medium | Negative |
| BOOK-CRT-009 | Create Booking | No auth | Active experience | 1. POST /api/bookings | No token | 401 Unauthorized | High | Negative |
| BOOK-CRT-010 | Create Booking | Null experienceId | None | 1. POST /api/bookings | `{"experienceId": null}` | 400 Bad Request | Medium | Edge Case |
| BOOK-CRT-011 | Create Booking | Empty experienceId | None | 1. POST /api/bookings | `{"experienceId": ""}` | 400 Bad Request | Medium | Edge Case |
| BOOK-CRT-012 | Create Booking | Duplicate booking same experience | Previous booking exists | 1. Create booking 2. Create again | Same experienceId | Depends on business logic (allow/deny) | Medium | Edge Case |
| BOOK-CRT-013 | Create Booking | Multiple bookings different experiences | User authenticated | 1. Book exp1 2. Book exp2 | Two different experienceIds | Both created successfully | Medium | Positive |
| BOOK-CRT-014 | Create Booking | Verify booking has createdAt | Active experience | 1. POST /api/bookings | `{"experienceId": "valid-uuid"}` | Booking has createdAt timestamp | Medium | Positive |
| BOOK-CRT-015 | Create Booking | Verify booking userId matches | User authenticated | 1. POST /api/bookings 2. Check userId | `{"experienceId": "valid-uuid"}` | Booking userId matches auth user | High | Positive |

### 4.2 List Bookings

| Test Case ID | Module | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Type |
|--------------|--------|---------------|---------------|------------|-----------|-----------------|----------|------|
| BOOK-LST-001 | List Bookings | List all user bookings | User has bookings | 1. GET /api/bookings | Bearer token | 200 OK, user's bookings only | High | Positive |
| BOOK-LST-002 | List Bookings | Filter by PENDING status | Mixed status bookings | 1. GET /api/bookings?status=PENDING | Bearer token | 200 OK, only PENDING bookings | High | Positive |
| BOOK-LST-003 | List Bookings | Filter by CONFIRMED status | Confirmed bookings exist | 1. GET /api/bookings?status=CONFIRMED | Bearer token | 200 OK, only CONFIRMED bookings | High | Positive |
| BOOK-LST-004 | List Bookings | Filter by CANCELLED status | Cancelled bookings exist | 1. GET /api/bookings?status=CANCELLED | Bearer token | 200 OK, only CANCELLED bookings | High | Positive |
| BOOK-LST-005 | List Bookings | User with no bookings | New user | 1. GET /api/bookings | Bearer token | 200 OK, empty array | High | Positive |
| BOOK-LST-006 | List Bookings | No auth | None | 1. GET /api/bookings | No token | 401 Unauthorized | High | Negative |
| BOOK-LST-007 | List Bookings | Invalid status filter | None | 1. GET /api/bookings?status=INVALID | Bearer token | 400 Bad Request or ignore filter | Medium | Edge Case |
| BOOK-LST-008 | List Bookings | Case sensitivity in status | Pending bookings | 1. GET /api/bookings?status=pending | Bearer token | Should match (case handling) | Medium | Edge Case |
| BOOK-LST-009 | List Bookings | User cannot see other's bookings | Multiple users | 1. User A creates booking 2. User B lists | Bearer token (User B) | User B cannot see User A's bookings | High | Security |
| BOOK-LST-010 | List Bookings | Bookings include experience | User has bookings | 1. GET /api/bookings | Bearer token | Each booking has experience details | High | Positive |
| BOOK-LST-011 | List Bookings | Bookings ordered by date | Multiple bookings | 1. GET /api/bookings | Bearer token | Ordered by createdAt (newest first) | Medium | Positive |

### 4.3 Get Single Booking

| Test Case ID | Module | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Type |
|--------------|--------|---------------|---------------|------------|-----------|-----------------|----------|------|
| BOOK-GET-001 | Get Booking | Get own booking | Booking exists | 1. GET /api/bookings/:id | Bearer token, own booking ID | 200 OK, booking details | High | Positive |
| BOOK-GET-002 | Get Booking | Get non-existent booking | None | 1. GET /api/bookings/:id | Bearer token, random UUID | 404 Not Found | High | Negative |
| BOOK-GET-003 | Get Booking | Get another user's booking | Other user's booking | 1. GET /api/bookings/:id | Bearer token, other's booking ID | 403 Forbidden or 404 | High | Security |
| BOOK-GET-004 | Get Booking | Invalid booking ID format | None | 1. GET /api/bookings/invalid | Bearer token | 400 Bad Request | Medium | Negative |
| BOOK-GET-005 | Get Booking | No auth | Booking exists | 1. GET /api/bookings/:id | No token | 401 Unauthorized | High | Negative |
| BOOK-GET-006 | Get Booking | Verify all fields | Booking exists | 1. GET /api/bookings/:id | Bearer token | id, status, externalRef, userId, experienceId, experience, createdAt, confirmedAt | High | Positive |
| BOOK-GET-007 | Get Booking | CONFIRMED booking has confirmedAt | Confirmed booking | 1. GET /api/bookings/:id | Bearer token | confirmedAt is set | High | Positive |
| BOOK-GET-008 | Get Booking | PENDING booking no confirmedAt | Pending booking | 1. GET /api/bookings/:id | Bearer token | confirmedAt is null | Medium | Positive |

---

## 5. REWARDS TEST CASES

| Test Case ID | Module | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Type |
|--------------|--------|---------------|---------------|------------|-----------|-----------------|----------|------|
| REW-001 | Rewards | Get rewards for new user | New user | 1. GET /api/rewards | Bearer token | 200 OK, 0 points | High | Positive |
| REW-002 | Rewards | Get rewards after profile complete | Profile completed | 1. Complete setup 2. GET /api/rewards | Bearer token | 200 OK, 10 points | High | Positive |
| REW-003 | Rewards | Get rewards after quiz complete | Quiz + profile completed | 1. Complete quiz 2. Complete setup 3. GET /api/rewards | Bearer token | 200 OK, 15 points | High | Positive |
| REW-004 | Rewards | Get rewards after booking | Booking created | 1. Create booking 2. GET /api/rewards | Bearer token | 200 OK, includes 20 points | High | Positive |
| REW-005 | Rewards | Cumulative points | Multiple actions | 1. Complete profile 2. Quiz 3. Booking 4. GET /api/rewards | Bearer token | 200 OK, 35 points (10+5+20) | High | Positive |
| REW-006 | Rewards | Get rewards no auth | None | 1. GET /api/rewards | No token | 401 Unauthorized | High | Negative |
| REW-007 | Rewards | Points don't decrease | User has points | 1. Any action 2. GET /api/rewards | Bearer token | Points >= previous amount | Medium | Edge Case |
| REW-008 | Rewards | Multiple bookings add points | Multiple bookings | 1. Create booking1 2. Create booking2 3. GET /api/rewards | Bearer token | 40 points from bookings | High | Positive |
| REW-009 | Rewards | Points persist across sessions | Points earned | 1. Earn points 2. Logout 3. Login 4. GET /api/rewards | Bearer token | Same points as before | High | Positive |
| REW-010 | Rewards | Double profile complete no extra points | Already completed | 1. Complete setup twice 2. GET /api/rewards | Bearer token | Only 10 points (not 20) | High | Edge Case |

---

## 6. ADMIN TEST CASES

### 6.1 Admin Authentication

| Test Case ID | Module | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Type |
|--------------|--------|---------------|---------------|------------|-----------|-----------------|----------|------|
| ADM-AUTH-001 | Admin Auth | Admin login with authorized email | Email in ADMIN_EMAILS | 1. Send OTP 2. Verify OTP | `{"email": "admin@abundance.com"}` | 200 OK, token, user.isAdmin: true | High | Positive |
| ADM-AUTH-002 | Admin Auth | Admin login case-insensitive | ADMIN@ABUNDANCE.COM in list | 1. Login with lowercase | `{"email": "admin@abundance.com"}` | 200 OK, admin recognized | High | Positive |
| ADM-AUTH-003 | Admin Auth | Non-admin accessing admin endpoint | Regular user | 1. GET /api/admin/experiences | Bearer token (non-admin) | 403 Forbidden | High | Negative |
| ADM-AUTH-004 | Admin Auth | Admin token on regular endpoint | Admin user | 1. GET /api/experiences | Admin bearer token | 200 OK, works normally | Medium | Positive |

### 6.2 Admin Create Experience

| Test Case ID | Module | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Type |
|--------------|--------|---------------|---------------|------------|-----------|-----------------|----------|------|
| ADM-CRT-001 | Create Experience | Create with required fields only | Admin authenticated | 1. POST /api/admin/experiences | `{"title": "Yoga Retreat", "city": "Mumbai", "category": "Retreat"}` | 201 Created, experience with defaults | High | Positive |
| ADM-CRT-002 | Create Experience | Create with all fields | Admin authenticated | 1. POST /api/admin/experiences | `{"title": "Full Retreat", "city": "Delhi", "category": "Meditation", "description": "A peaceful retreat", "price": 5000, "imageUrl": "https://...", "hostName": "Guru Ji", "startDate": "2024-03-01", "endDate": "2024-03-05", "featured": true, "interests": ["meditation", "yoga"]}` | 201 Created, all fields set | High | Positive |
| ADM-CRT-003 | Create Experience | Create without title | Admin authenticated | 1. POST /api/admin/experiences | `{"city": "Mumbai", "category": "Retreat"}` | 400 Bad Request, title required | High | Negative |
| ADM-CRT-004 | Create Experience | Create without city | Admin authenticated | 1. POST /api/admin/experiences | `{"title": "Test", "category": "Retreat"}` | 400 Bad Request, city required | High | Negative |
| ADM-CRT-005 | Create Experience | Create without category | Admin authenticated | 1. POST /api/admin/experiences | `{"title": "Test", "city": "Mumbai"}` | 400 Bad Request, category required | High | Negative |
| ADM-CRT-006 | Create Experience | Create with invalid category | Admin authenticated | 1. POST /api/admin/experiences | `{"title": "Test", "city": "Mumbai", "category": "InvalidCat"}` | 400 Bad Request, invalid category | High | Negative |
| ADM-CRT-007 | Create Experience | Valid categories list | Admin authenticated | 1. Create with each valid category | Categories: Retreat, Meditation, Sound Healing, Astrology, Tarot, Mental Health, Bhajan Rave, Conscious Club | 201 Created for each | High | Positive |
| ADM-CRT-008 | Create Experience | Valid Indian cities | Admin authenticated | 1. Create with various cities | Cities: Mumbai, Delhi, Bangalore, Chennai, Kolkata, Hyderabad, Pune, Jaipur, Goa | 201 Created for each | High | Positive |
| ADM-CRT-009 | Create Experience | Non-admin create attempt | Regular user | 1. POST /api/admin/experiences | Bearer (non-admin) | 403 Forbidden | High | Security |
| ADM-CRT-010 | Create Experience | No auth | None | 1. POST /api/admin/experiences | No token | 401 Unauthorized | High | Negative |
| ADM-CRT-011 | Create Experience | Empty title | Admin authenticated | 1. POST /api/admin/experiences | `{"title": "", "city": "Mumbai", "category": "Retreat"}` | 400 Bad Request | Medium | Negative |
| ADM-CRT-012 | Create Experience | Negative price | Admin authenticated | 1. POST /api/admin/experiences | `{"title": "Test", "city": "Mumbai", "category": "Retreat", "price": -100}` | 400 Bad Request | Medium | Edge Case |
| ADM-CRT-013 | Create Experience | Zero price (free) | Admin authenticated | 1. POST /api/admin/experiences | `{"title": "Free Event", "city": "Mumbai", "category": "Retreat", "price": 0}` | 201 Created, price: 0 | Medium | Positive |
| ADM-CRT-014 | Create Experience | Invalid date format | Admin authenticated | 1. POST /api/admin/experiences | `{"title": "Test", "city": "Mumbai", "category": "Retreat", "startDate": "invalid"}` | 400 Bad Request | Medium | Negative |
| ADM-CRT-015 | Create Experience | End date before start date | Admin authenticated | 1. POST /api/admin/experiences | `{"title": "Test", "city": "Mumbai", "category": "Retreat", "startDate": "2024-03-10", "endDate": "2024-03-05"}` | 400 Bad Request | Medium | Edge Case |
| ADM-CRT-016 | Create Experience | Very long title | Admin authenticated | 1. POST /api/admin/experiences | `{"title": "a" * 1000, ...}` | 400 Bad Request, title too long | Low | Edge Case |
| ADM-CRT-017 | Create Experience | XSS in title | Admin authenticated | 1. POST /api/admin/experiences | `{"title": "<script>alert(1)</script>", ...}` | 201 (escaped) or 400 | Medium | Security |
| ADM-CRT-018 | Create Experience | Default isActive true | Admin authenticated | 1. POST /api/admin/experiences (no isActive) | Required fields only | isActive: true by default | High | Positive |
| ADM-CRT-019 | Create Experience | Default featured false | Admin authenticated | 1. POST /api/admin/experiences (no featured) | Required fields only | featured: false by default | Medium | Positive |

### 6.3 Admin Update Experience

| Test Case ID | Module | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Type |
|--------------|--------|---------------|---------------|------------|-----------|-----------------|----------|------|
| ADM-UPD-001 | Update Experience | Update single field | Experience exists | 1. PUT /api/admin/experiences/:id | `{"title": "New Title"}` | 200 OK, title updated | High | Positive |
| ADM-UPD-002 | Update Experience | Update multiple fields | Experience exists | 1. PUT /api/admin/experiences/:id | `{"title": "New", "price": 2000, "featured": true}` | 200 OK, all fields updated | High | Positive |
| ADM-UPD-003 | Update Experience | Update non-existent | Admin authenticated | 1. PUT /api/admin/experiences/:id | Random UUID | 404 Not Found | High | Negative |
| ADM-UPD-004 | Update Experience | Invalid ID format | Admin authenticated | 1. PUT /api/admin/experiences/invalid | Valid body | 400 Bad Request | Medium | Negative |
| ADM-UPD-005 | Update Experience | Non-admin update | Regular user | 1. PUT /api/admin/experiences/:id | Bearer (non-admin) | 403 Forbidden | High | Security |
| ADM-UPD-006 | Update Experience | No auth | Experience exists | 1. PUT /api/admin/experiences/:id | No token | 401 Unauthorized | High | Negative |
| ADM-UPD-007 | Update Experience | Empty update body | Experience exists | 1. PUT /api/admin/experiences/:id | `{}` | 400 or 200 (no changes) | Medium | Edge Case |
| ADM-UPD-008 | Update Experience | Update to invalid category | Experience exists | 1. PUT /api/admin/experiences/:id | `{"category": "Invalid"}` | 400 Bad Request | Medium | Negative |
| ADM-UPD-009 | Update Experience | Partial update preserves fields | Experience exists | 1. Update title only 2. GET experience | `{"title": "New"}` | Other fields unchanged | High | Positive |
| ADM-UPD-010 | Update Experience | Reactivate experience | Inactive experience | 1. PUT /api/admin/experiences/:id | `{"isActive": true}` | 200 OK, experience active | High | Positive |

### 6.4 Admin Delete (Deactivate) Experience

| Test Case ID | Module | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Type |
|--------------|--------|---------------|---------------|------------|-----------|-----------------|----------|------|
| ADM-DEL-001 | Delete Experience | Deactivate experience | Active experience | 1. DELETE /api/admin/experiences/:id | Admin token | 200 OK, isActive: false | High | Positive |
| ADM-DEL-002 | Delete Experience | Verify soft delete | Deactivated experience | 1. DELETE experience 2. Admin list 3. User list | Admin token | Admin sees it, user doesn't | High | Positive |
| ADM-DEL-003 | Delete Experience | Delete non-existent | Admin authenticated | 1. DELETE /api/admin/experiences/:id | Random UUID | 404 Not Found | High | Negative |
| ADM-DEL-004 | Delete Experience | Non-admin delete | Regular user | 1. DELETE /api/admin/experiences/:id | Bearer (non-admin) | 403 Forbidden | High | Security |
| ADM-DEL-005 | Delete Experience | No auth | Experience exists | 1. DELETE /api/admin/experiences/:id | No token | 401 Unauthorized | High | Negative |
| ADM-DEL-006 | Delete Experience | Delete already inactive | Inactive experience | 1. DELETE /api/admin/experiences/:id | Admin token | 200 OK (idempotent) or 400 | Medium | Edge Case |
| ADM-DEL-007 | Delete Experience | Bookings for deleted exp | Experience has bookings | 1. Create booking 2. Delete experience | Admin token | Experience deleted, booking intact | High | Edge Case |

### 6.5 Admin List Experiences

| Test Case ID | Module | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Type |
|--------------|--------|---------------|---------------|------------|-----------|-----------------|----------|------|
| ADM-LST-001 | Admin List | List includes inactive | Active + inactive exist | 1. GET /api/admin/experiences | Admin token | 200 OK, includes inactive | High | Positive |
| ADM-LST-002 | Admin List | Non-admin access | Regular user | 1. GET /api/admin/experiences | Bearer (non-admin) | 403 Forbidden | High | Security |
| ADM-LST-003 | Admin List | No auth | None | 1. GET /api/admin/experiences | No token | 401 Unauthorized | High | Negative |
| ADM-LST-004 | Admin List | Verify isActive field visible | Mixed experiences | 1. GET /api/admin/experiences | Admin token | All have isActive field | High | Positive |

---

## 7. WEBHOOK TEST CASES

| Test Case ID | Module | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Type |
|--------------|--------|---------------|---------------|------------|-----------|-----------------|----------|------|
| WH-001 | Webhook | Booking ref in body (booking_ref) | Booking exists | 1. POST /api/webhooks/booking | `{"booking_ref": "ext-uuid", "status": "confirmed"}` | 200 OK, booking CONFIRMED | High | Positive |
| WH-002 | Webhook | Booking ref in body (reference) | Booking exists | 1. POST /api/webhooks/booking | `{"reference": "ext-uuid", "status": "confirmed"}` | 200 OK, booking CONFIRMED | High | Positive |
| WH-003 | Webhook | Booking ref in body (externalRef) | Booking exists | 1. POST /api/webhooks/booking | `{"externalRef": "ext-uuid", "status": "confirmed"}` | 200 OK, booking CONFIRMED | High | Positive |
| WH-004 | Webhook | Booking ref in header | Booking exists | 1. POST /api/webhooks/booking | Header: `X-Booking-Ref: ext-uuid`, Body: `{"status": "confirmed"}` | 200 OK, booking CONFIRMED | High | Positive |
| WH-005 | Webhook | Status: confirmed | Booking exists | 1. POST /api/webhooks/booking | `{"booking_ref": "uuid", "status": "confirmed"}` | Booking status: CONFIRMED | High | Positive |
| WH-006 | Webhook | Status: success | Booking exists | 1. POST /api/webhooks/booking | `{"booking_ref": "uuid", "status": "success"}` | Booking status: CONFIRMED | High | Positive |
| WH-007 | Webhook | Status: completed | Booking exists | 1. POST /api/webhooks/booking | `{"booking_ref": "uuid", "status": "completed"}` | Booking status: CONFIRMED | High | Positive |
| WH-008 | Webhook | Status: cancelled | Booking exists | 1. POST /api/webhooks/booking | `{"booking_ref": "uuid", "status": "cancelled"}` | Booking status: CANCELLED | High | Positive |
| WH-009 | Webhook | Status: failed | Booking exists | 1. POST /api/webhooks/booking | `{"booking_ref": "uuid", "status": "failed"}` | Booking status: CANCELLED | High | Positive |
| WH-010 | Webhook | Status: canceled (US spelling) | Booking exists | 1. POST /api/webhooks/booking | `{"booking_ref": "uuid", "status": "canceled"}` | Booking status: CANCELLED | High | Positive |
| WH-011 | Webhook | confirmedAt set on CONFIRMED | Booking exists | 1. POST with confirmed status 2. GET booking | Confirmed webhook | confirmedAt timestamp set | High | Positive |
| WH-012 | Webhook | Invalid booking reference | None | 1. POST /api/webhooks/booking | `{"booking_ref": "invalid-uuid", "status": "confirmed"}` | 200 OK (webhook always 200) | High | Edge Case |
| WH-013 | Webhook | Missing reference | None | 1. POST /api/webhooks/booking | `{"status": "confirmed"}` | 200 OK (logged but no update) | High | Edge Case |
| WH-014 | Webhook | Always returns 200 | Any scenario | 1. POST /api/webhooks/booking with any data | Various payloads | Always 200 OK | High | Positive |
| WH-015 | Webhook | Provider in header | Booking exists | 1. POST /api/webhooks/booking | Header: `X-Provider: partner1` | 200 OK, provider logged | Medium | Positive |
| WH-016 | Webhook | Provider in body | Booking exists | 1. POST /api/webhooks/booking | `{"booking_ref": "uuid", "status": "confirmed", "provider": "partner2"}` | 200 OK, provider logged | Medium | Positive |
| WH-017 | Webhook | Webhook logged | Any webhook call | 1. POST /api/webhooks/booking 2. Check WebhookLog table | Any payload | Log entry created | High | Positive |
| WH-018 | Webhook | Empty body | None | 1. POST /api/webhooks/booking | `{}` | 200 OK | Medium | Edge Case |
| WH-019 | Webhook | Malformed JSON | None | 1. POST /api/webhooks/booking | Invalid JSON | 400 Bad Request or 200 OK | Medium | Edge Case |
| WH-020 | Webhook | Unknown status | Booking exists | 1. POST /api/webhooks/booking | `{"booking_ref": "uuid", "status": "unknown"}` | 200 OK, status unchanged | Medium | Edge Case |
| WH-021 | Webhook | Case sensitivity in status | Booking exists | 1. POST /api/webhooks/booking | `{"booking_ref": "uuid", "status": "CONFIRMED"}` | Check if case-insensitive | Medium | Edge Case |
| WH-022 | Webhook | Update already confirmed | Confirmed booking | 1. Confirm booking 2. Send cancel webhook | `{"booking_ref": "uuid", "status": "cancelled"}` | 200 OK, verify new status | Medium | Edge Case |
| WH-023 | Webhook | Duplicate webhook | Booking exists | 1. Send same webhook twice | Same payload | Idempotent handling | Medium | Edge Case |
| WH-024 | Webhook | Large payload | None | 1. POST /api/webhooks/booking | Very large JSON body | 200 OK or 413 Payload too large | Low | Edge Case |

---

## 8. HEALTH CHECK TEST CASES

| Test Case ID | Module | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Type |
|--------------|--------|---------------|---------------|------------|-----------|-----------------|----------|------|
| HEALTH-001 | Health | Basic health check | Server running | 1. GET /health | None | 200 OK, `{"status": "ok", ...}` | High | Positive |
| HEALTH-002 | Health | Response includes timestamp | Server running | 1. GET /health | None | timestamp field present | Medium | Positive |
| HEALTH-003 | Health | Response includes uptime | Server running | 1. GET /health | None | uptime field (number) present | Medium | Positive |
| HEALTH-004 | Health | No auth required | Server running | 1. GET /health without auth | No token | 200 OK | High | Positive |
| HEALTH-005 | Health | Uptime increases | Server running | 1. GET /health 2. Wait 5s 3. GET /health | None | Second uptime > first | Low | Positive |

---

## 9. TEST DATA REFERENCE

### 9.1 Valid Test Emails
| Type | Email | Purpose |
|------|-------|---------|
| Admin | admin@abundance.com | Admin operations |
| Admin | superadmin@abundance.com | Admin operations |
| Regular User | user1@test.com | Standard user flows |
| Regular User | user2@test.com | Multi-user scenarios |
| New User | newuser@test.com | Registration flows |
| Edge Case | user+tag@test.com | Special char email |
| Edge Case | USER@TEST.COM | Case sensitivity |

### 9.2 Valid Indian Cities
| City | State |
|------|-------|
| Mumbai | Maharashtra |
| Delhi | Delhi |
| Bangalore | Karnataka |
| Chennai | Tamil Nadu |
| Kolkata | West Bengal |
| Hyderabad | Telangana |
| Pune | Maharashtra |
| Jaipur | Rajasthan |
| Goa | Goa |
| Ahmedabad | Gujarat |
| Kochi | Kerala |
| Rishikesh | Uttarakhand |

### 9.3 Valid Experience Categories
| Category | Description |
|----------|-------------|
| Retreat | Multi-day offline retreats |
| Meditation | Meditation sessions |
| Sound Healing | Sound healing workshops |
| Astrology | Astrology readings |
| Tarot | Tarot card readings |
| Mental Health | Mental wellness workshops |
| Bhajan Rave | Bhajan rave events |
| Conscious Club | Conscious clubbing events |

### 9.4 Valid Interests
| Interest | Description |
|----------|-------------|
| meditation | Meditation practices |
| yoga | Yoga sessions |
| astrology | Astrological interests |
| tarot | Tarot readings |
| sound-healing | Sound healing |
| mental-health | Mental wellness |
| spirituality | Spiritual growth |
| wellness | General wellness |
| conscious-living | Mindful lifestyle |
| breathwork | Breathing practices |

### 9.5 Sample Experience Data

```json
{
  "minimal": {
    "title": "Morning Yoga Session",
    "city": "Mumbai",
    "category": "Retreat"
  },
  "full": {
    "title": "Weekend Meditation Retreat",
    "description": "A peaceful 3-day retreat focusing on mindfulness and inner peace. Join us in the serene hills of Rishikesh.",
    "city": "Rishikesh",
    "category": "Meditation",
    "price": 15000,
    "imageUrl": "https://example.com/retreat.jpg",
    "hostName": "Guru Ananda",
    "startDate": "2024-04-01T09:00:00Z",
    "endDate": "2024-04-03T18:00:00Z",
    "featured": true,
    "interests": ["meditation", "yoga", "spirituality"]
  }
}
```

### 9.6 Sample Booking Status Flow
| Initial Status | Webhook Status | Final Status | confirmedAt |
|----------------|----------------|--------------|-------------|
| PENDING | confirmed | CONFIRMED | Set |
| PENDING | success | CONFIRMED | Set |
| PENDING | completed | CONFIRMED | Set |
| PENDING | cancelled | CANCELLED | null |
| PENDING | failed | CANCELLED | null |
| PENDING | canceled | CANCELLED | null |
| CONFIRMED | cancelled | CANCELLED | Preserved or cleared |
| CANCELLED | confirmed | CONFIRMED | Set |

### 9.7 Points Reference
| Action | Points | Notes |
|--------|--------|-------|
| Profile Completion | 10 | One-time |
| Quiz Completion | 5 | One-time, requires profile complete |
| Booking Creation | 20 | Per booking |

### 9.8 UUID Examples for Testing
| Type | Example | Use Case |
|------|---------|----------|
| Valid | 550e8400-e29b-41d4-a716-446655440000 | Standard operations |
| Valid | 6ba7b810-9dad-11d1-80b4-00c04fd430c8 | Alternative valid |
| Invalid | not-a-uuid | Format validation |
| Invalid | 123 | Short format test |
| Invalid | | Empty string test |

---

## 10. GOOGLE SHEETS IMPORT - TAB-SEPARATED FORMAT

For easy Google Sheets import, copy each section below (without headers) and paste into Google Sheets, then use Data > Split text to columns with TAB delimiter.

### Quick Import Instructions:
1. Create a new Google Sheet
2. Copy a table section (including header row)
3. Paste into cell A1
4. Go to Data > Split text to columns
5. Select "Tab" as separator
6. Repeat for each test case category

### Priority Legend:
- **High**: Must test before release
- **Medium**: Should test before release
- **Low**: Nice to have, test if time permits

### Type Legend:
- **Positive**: Expected successful behavior
- **Negative**: Expected error/failure handling
- **Edge Case**: Boundary conditions and unusual inputs
- **Security**: Security-related validations

---

## Document Version
- **Version**: 1.0
- **Created**: December 2024
- **Platform**: Abundance Movement
- **Total Test Cases**: 200+
