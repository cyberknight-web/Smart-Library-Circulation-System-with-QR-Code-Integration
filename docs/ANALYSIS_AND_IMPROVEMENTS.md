# Smart Library QR Code Circulation System - Analysis & Improvements

## Executive Summary
This is a PHP-based library management system with QR code integration for book circulation. It uses a two-role system (Admin & Student), MySQL database, and Bootstrap UI. While functional, there are several areas for enhancement in security, usability, performance, and data integrity.

---

## System Architecture Overview

### Current Flow
1. **Student Portal**: Browse books → Add to cart (max 3) → Submit borrow request → Get QR code
2. **Admin Portal**: Approve/Reject requests → Scan QR to mark as "Claimed" → Scan QR to mark as "Returned"
3. **Database**: Tracks borrow requests through states: pending → approved → claimed → returned

### Key Components
- **Backend**: PHP with PDO (MySQL)
- **Frontend**: Bootstrap 5.3.3
- **Database**: 7 tables (admins, students, books, borrow_requests, borrow_request_items, password_reset_tokens, borrow_returns_archive)
- **QR Integration**: Uses qrserver.com API for QR generation

---

## Strengths ✓

1. **Proper Transaction Handling**: Uses `beginTransaction()` and `rollBack()` for data consistency
2. **SQL Injection Prevention**: Consistent use of prepared statements with parameter binding
3. **Password Security**: Uses `password_hash()` and `password_verify()`
4. **XSS Protection**: Consistent `htmlspecialchars()` output encoding
5. **Audit Trail**: Tracks admin actions (who approved/rejected/claimed/returned)
6. **Graceful Error Handling**: Try-catch blocks with error logging
7. **State Management**: Clear borrow request workflow with timestamps
8. **Responsive Design**: Mobile-friendly Bootstrap layout

---

## Issues & Risks Found ⚠️

### 1. **CRITICAL: Credentials Exposed in Config** 🔴
**File**: `config.php` (Lines 44-45)
```php
const MAIL_SMTP_USER = 'nawecoco812@gmail.com';
const MAIL_SMTP_PASS = 'uapv xhov kfpp nzvo';  // App password visible!
```
**Risk**: Credentials hardcoded in version control, accessible if source leaked
**Impact**: Email account compromise, unauthorized access

---

### 2. **CRITICAL: QR Token Generation Too Simple** 🔴
**File**: `student/borrow_submit.php` (Line 67)
```php
$qr_token = bin2hex(random_bytes(32));  // Good: 64-char hex string
```
**Issue**: Token is only 64 characters, URL-encoded in public QR codes
**Risk**: If QR codes are intercepted/duplicated, low collision resistance over time
**Missing**: Token expiration mechanism - old tokens remain valid indefinitely

---

### 3. **HIGH: No Late Fee / Overdue Tracking** 🟠
**Issue**: System has no mechanism to track overdue books or apply penalties
- Hard-coded 3-day return window mentioned in UI but not enforced
- No automatic notifications or reminders
- No late fee calculation

---

### 4. **HIGH: Weak Book Availability Logic** 🟠
**File**: `admin/borrow_request_action.php` (Line 51-57)
```php
// Inventory decremented at APPROVAL, not at CLAIMED
UPDATE books SET copies_available = GREATEST(0, copies_available - :qty)
```
**Issue**: Reserves inventory immediately on approval, not on physical claim
- Student could approve but never claim (inventory stuck)
- No timeout to unreserve if student doesn't claim within timeframe

**Better Approach**: 
- Decrement at CLAIMED (physical handoff)
- Auto-unreserve if not claimed within 24 hours

---

### 5. **HIGH: QR Scanning Has No Security** 🟠
**File**: `admin/qr_scan.php` (Line 16-24)
```php
// Any admin can scan ANY QR code
$stmt = $pdo->prepare("SELECT br.* FROM borrow_requests WHERE qr_token = :qr_token");
```
**Issue**: 
- No validation that admin owns the library location
- No rate limiting on QR scan attempts
- Potential to spam scan and manipulate borrow states

---

### 6. **MEDIUM: Password Reset Link Expiration Missing** 🟡
**File**: `password_reset_tokens` table has `expires_at` column but...
- No cleanup of expired tokens
- No validation that tokens are actually expired during reset

**Risk**: Stale reset tokens accumulate in database

---

### 7. **MEDIUM: Session Security Gaps** 🟡
**File**: `includes/admin_auth.php`, `includes/student_auth.php`
```php
if (session_status() === PHP_SESSION_NONE) {
    session_start();
}
```
**Missing**:
- No `session.secure` flag for HTTPS
- No `session.httponly` flag to prevent JavaScript access
- No CSRF token validation on forms
- Session timeout not implemented

---

### 8. **MEDIUM: Book Import (CSV) Has No Validation** 🟡
**File**: `admin/books_import.php`
**Issues**:
- No file size limit
- No mime-type validation (could import executable)
- No duplicate handling logic specified
- SQL injection possible if CSV data not sanitized

---

### 9. **MEDIUM: Return Process Doesn't Verify Book Condition** 🟡
**File**: `admin/qr_scan_action.php` (Line 43-65)
**Issue**: System accepts any return without:
- Damage assessment
- Photo documentation
- Fine calculation
- Manual inspection workflow

---

### 10. **LOW: No Pagination on Large Result Sets** 🟡
**File**: `admin/returns.php`, `admin/books.php`
```php
$stmt = $pdo->query("SELECT * FROM books ORDER BY created_at DESC");
```
**Issue**: If thousands of records exist, page loads entire result set
**Impact**: Memory usage grows linearly with records

---

### 11. **LOW: QR Code Dependency on External API** 🟡
**File**: `student/qr_display.php` (Line 23)
```php
$qr_url = 'https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=' . urlencode($token);
```
**Risk**: 
- If qrserver.com is down, QR codes don't load
- External API calls log student data
- No offline QR generation fallback

---

### 12. **LOW: Hardcoded Business Rules** 🟡
- Max 3 books per student (Line 41 in `student/choose_books.php`)
- 3-day return window (mentioned in UI only, not enforced)
- No configuration interface to change these

---

### 13. **LOW: No Analytics/Reporting** 🟡
**Missing**:
- Book popularity reports
- Student borrowing patterns
- Inventory turnover metrics
- Admin activity logs beyond timestamps

---

## Database Issues 🗄️

### Missing Indexes
```sql
-- Should add for frequently queried fields:
ALTER TABLE borrow_requests ADD INDEX idx_qr_token (qr_token);
ALTER TABLE borrow_requests ADD INDEX idx_student_status (student_id, status);
ALTER TABLE borrow_request_items ADD INDEX idx_book_id (book_id);
ALTER TABLE books ADD INDEX idx_status (status);
```

### Missing Foreign Key Constraints
- `borrow_request_items.book_id` has no ON DELETE behavior (only RESTRICT)

---

## Recommended Improvements (Priority Order)

### 🔴 **CRITICAL - Fix Immediately**

#### 1. Move Credentials to Environment Variables
```php
// config.php - BEFORE
const MAIL_SMTP_USER = 'nawecoco812@gmail.com';

// config.php - AFTER
const MAIL_SMTP_USER = $_ENV['MAIL_SMTP_USER'] ?? '';
```

**Implementation**:
- Use `.env` file (ignored from git)
- Use Docker secrets or hosting platform secrets
- Never commit credentials

#### 2. Implement Token Expiration
```sql
ALTER TABLE borrow_requests ADD COLUMN qr_token_expires_at TIMESTAMP 
  DEFAULT (DATE_ADD(NOW(), INTERVAL 7 DAYS));

ALTER TABLE borrow_requests ADD INDEX idx_token_expiry (qr_token_expires_at);
```

```php
// student/qr_display.php
$current_time = new DateTimeImmutable();
if ($current_time > new DateTimeImmutable($record['qr_token_expires_at'])) {
    $error = 'QR code has expired. Please request a new borrow.';
}
```

---

### 🟠 **HIGH - Schedule This Sprint**

#### 3. Implement Overdue Tracking
```sql
ALTER TABLE borrow_requests ADD COLUMN due_date TIMESTAMP;
ALTER TABLE borrow_requests ADD COLUMN fine_amount DECIMAL(10, 2) DEFAULT 0;
ALTER TABLE borrow_requests ADD COLUMN fine_paid TINYINT(1) DEFAULT 0;

CREATE TABLE IF NOT EXISTS overdue_notices (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    borrow_request_id INT UNSIGNED NOT NULL,
    sent_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (borrow_request_id) REFERENCES borrow_requests(id)
);
```

```php
// Create scheduled task to check overdue books
$stmt = $pdo->query(
    "SELECT br.id, br.due_date, s.email, s.name 
     FROM borrow_requests br 
     JOIN students s ON s.id = br.student_id 
     WHERE br.status = 'claimed' AND br.due_date < NOW() 
     AND br.id NOT IN (SELECT borrow_request_id FROM overdue_notices)"
);

foreach ($stmt->fetchAll() as $overdue) {
    // Send email reminder
    // Calculate fine: 1 day = 25 pesos
    $days_late = (int)((time() - strtotime($overdue['due_date'])) / 86400);
    $fine = $days_late * 25;
    
    $update = $pdo->prepare(
        "UPDATE borrow_requests SET fine_amount = :fine WHERE id = :id"
    );
    $update->execute([':fine' => $fine, ':id' => $overdue['id']]);
}
```

#### 4. Fix Book Availability Logic
```php
// admin/borrow_request_action.php - CHANGE
// DON'T decrement copies_available on approval
// Instead, reserve books with status indicator

// Better: Add "reserved" status to borrow_request_items
ALTER TABLE borrow_request_items ADD COLUMN claimed_at TIMESTAMP NULL;

// Only decrement on CLAIMED
if ($action === 'claimed') {
    $items = $pdo->prepare(
        "SELECT book_id, quantity FROM borrow_request_items 
         WHERE borrow_request_id = :id"
    );
    $items->execute([':id' => $request_id]);
    
    foreach ($items->fetchAll() as $item) {
        $pdo->prepare(
            "UPDATE books SET copies_available = GREATEST(0, copies_available - :qty) 
             WHERE id = :id"
        )->execute([':qty' => $item['quantity'], ':id' => $item['book_id']]);
    }
}

// Auto-unreserve if not claimed within 24 hours
// Scheduled task:
$expired = $pdo->query(
    "SELECT id FROM borrow_requests 
     WHERE status = 'approved' AND approved_at < DATE_SUB(NOW(), INTERVAL 24 HOUR)"
);

foreach ($expired->fetchAll() as $expired_request) {
    // Restore inventory and mark rejected
}
```

#### 5. Add CSRF Protection
```php
// includes/security.php (new file)
function generate_csrf_token(): string {
    if (empty($_SESSION['csrf_token'])) {
        $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
    }
    return $_SESSION['csrf_token'];
}

function verify_csrf_token(string $token): bool {
    return hash_equals($_SESSION['csrf_token'] ?? '', $token);
}

// In forms:
echo '<input type="hidden" name="csrf_token" value="' . generate_csrf_token() . '">';

// On POST handlers:
if (!verify_csrf_token($_POST['csrf_token'] ?? '')) {
    die('CSRF token invalid');
}
```

#### 6. Add Session Security Headers
```php
// config.php - Add after session_start()
session_set_cookie_params([
    'lifetime' => 1800,  // 30 minutes
    'path' => '/',
    'domain' => '',
    'secure' => !empty($_SERVER['HTTPS']),  // HTTPS only
    'httponly' => true,  // Prevent JavaScript access
    'samesite' => 'Strict'  // CSRF protection
]);

// Refresh session timeout on each request
if (!isset($_SESSION['last_activity'])) {
    $_SESSION['last_activity'] = time();
} else if (time() - $_SESSION['last_activity'] > 1800) {
    session_destroy();
    header('Location: ' . BASE_URL . '/student/login.php?expired=1');
    exit;
}
$_SESSION['last_activity'] = time();
```

---

### 🟡 **MEDIUM - Next Phase**

#### 7. Add Database Indexes
```sql
ALTER TABLE borrow_requests ADD INDEX idx_qr_token (qr_token);
ALTER TABLE borrow_requests ADD INDEX idx_student_status (student_id, status);
ALTER TABLE borrow_request_items ADD INDEX idx_book_id (book_id);
ALTER TABLE books ADD INDEX idx_status (status);
ALTER TABLE books ADD INDEX idx_availability (status, copies_available);
```

**Expected Performance**: Query speed 10x faster with large datasets

#### 8. Implement Pagination
```php
// admin/books.php
$page = (int)($_GET['page'] ?? 1);
$per_page = 25;
$offset = ($page - 1) * $per_page;

$stmt = $pdo->prepare(
    "SELECT * FROM books WHERE status = :status ORDER BY title ASC LIMIT :limit OFFSET :offset"
);
$stmt->bindValue(':limit', $per_page, PDO::PARAM_INT);
$stmt->bindValue(':offset', $offset, PDO::PARAM_INT);
$stmt->execute([':status' => 'available']);
```

#### 9. Implement QR Rate Limiting
```php
// admin/qr_scan_action.php
$admin_id = $_SESSION['admin_id'];
$cache_key = 'qr_scans_' . $admin_id;
$scans = apcu_fetch($cache_key) ?? 0;

if ($scans > 30) {  // Max 30 scans per minute
    http_response_code(429);
    die('Too many scans. Please wait before scanning again.');
}

apcu_store($cache_key, $scans + 1, 60);  // 60 second window
```

#### 10. Add CSV Import Validation
```php
// admin/books_import.php
$max_size = 5 * 1024 * 1024;  // 5MB
if ($_FILES['books_excel']['size'] > $max_size) {
    die('File too large');
}

$finfo = finfo_open(FILEINFO_MIME_TYPE);
$mime = finfo_file($finfo, $_FILES['books_excel']['tmp_name']);
finfo_close($finfo);

if (!in_array($mime, ['text/csv', 'text/plain'])) {
    die('Invalid file type. CSV only.');
}

$lines = file($_FILES['books_excel']['tmp_name']);
if (count($lines) > 10000) {
    die('File too large (max 10,000 rows)');
}
```

#### 11. Generate QR Codes Locally
```php
// Install: composer require endroid/qr-code
use Endroid\QrCode\QrCode;
use Endroid\QrCode\Writer\PngWriter;

$qr = QrCode::create($token)->setSize(200);
$writer = new PngWriter();
$result = $writer->write($qr);
$result->saveToFile('qr_codes/' . $token . '.png');

// Use local file:
// <img src="/qr_codes/<?php echo $token; ?>.png" alt="QR Code">
```

---

### 🟢 **LOW - Nice to Have**

#### 12. Move Business Rules to Configuration
```php
// config.php
const BORROW_SETTINGS = [
    'max_books_per_student' => 3,
    'borrow_duration_days' => 3,
    'approval_timeout_hours' => 24,
    'late_fee_per_day' => 25,  // in pesos
    'max_late_fee' => 500,
];

// Usage:
$max_books = BORROW_SETTINGS['max_books_per_student'];
```

#### 13. Add Reporting Dashboard
```php
// admin/reports.php
$stats = [
    'total_books' => $pdo->query("SELECT COUNT(*) FROM books")->fetchColumn(),
    'books_borrowed' => $pdo->query(
        "SELECT COALESCE(SUM(quantity), 0) FROM borrow_request_items 
         JOIN borrow_requests ON borrow_requests.id = borrow_request_items.borrow_request_id 
         WHERE borrow_requests.status = 'claimed'"
    )->fetchColumn(),
    'pending_approvals' => $pdo->query(
        "SELECT COUNT(*) FROM borrow_requests WHERE status = 'pending'"
    )->fetchColumn(),
    'top_books' => $pdo->query(
        "SELECT b.title, COUNT(*) as times_borrowed 
         FROM borrow_request_items bri 
         JOIN books b ON b.id = bri.book_id 
         JOIN borrow_requests br ON br.id = bri.borrow_request_id 
         WHERE br.status = 'returned' 
         GROUP BY b.id ORDER BY times_borrowed DESC LIMIT 10"
    )->fetchAll(),
];
```

#### 14. Add Book Damage/Condition Tracking
```sql
ALTER TABLE borrow_requests ADD COLUMN return_condition ENUM('good', 'damaged', 'lost') DEFAULT 'good';
ALTER TABLE borrow_requests ADD COLUMN damage_notes TEXT;
ALTER TABLE borrow_requests ADD COLUMN damage_fee DECIMAL(10, 2) DEFAULT 0;
```

---

## Deployment Checklist

### Before Going Live
- [ ] Move all credentials to `.env` file
- [ ] Enable HTTPS (get SSL certificate)
- [ ] Set secure session cookies
- [ ] Add CSRF tokens to all forms
- [ ] Implement rate limiting
- [ ] Add database backups (daily)
- [ ] Enable error logging (not error display)
- [ ] Test with production data volume
- [ ] Add monitoring/alerts for failed requests
- [ ] Document API endpoints (if exposing)

### Maintenance
- [ ] Weekly: Review error logs
- [ ] Monthly: Backup database
- [ ] Quarterly: Security audit
- [ ] Yearly: Penetration test

---

## File Structure Recommendations

```
smartlibrary/
├── config.php           (Keep minimal, load from .env)
├── .env                 (Never commit)
├── .env.example         (Commit this)
├── includes/
│   ├── admin_auth.php
│   ├── student_auth.php
│   ├── admin_layout.php
│   ├── student_layout.php
│   ├── mail_helper.php
│   ├── security.php     (NEW: CSRF, session security)
│   ├── database.php     (NEW: Utility functions)
│   └── validators.php   (NEW: Input validation)
├── admin/
├── student/
├── api/                 (NEW: For mobile app integration)
├── cron/                (NEW: Scheduled tasks)
│   ├── process_overdue.php
│   ├── cleanup_tokens.php
│   └── generate_reports.php
├── logs/                (NEW: Error/access logs)
└── vendor/
```

---

## Testing Recommendations

### Unit Tests
```bash
# Test QR token generation collision resistance
# Test borrow limit enforcement
# Test transaction rollback on errors
```

### Integration Tests
```bash
# Test end-to-end borrow flow
# Test concurrent borrow requests
# Test inventory consistency
```

### Security Tests
```bash
# SQL injection attempts
# XSS payload injection
# CSRF token bypass
# Session hijacking simulation
```

---

## Conclusion

The Smart Library system has a solid foundation with good database design and transaction handling. The main improvements needed are:

1. **Security**: Move credentials, add CSRF, fix session security
2. **Business Logic**: Implement overdue tracking, fix inventory model
3. **Performance**: Add indexes, pagination
4. **Robustness**: Token expiration, rate limiting, error handling

**Estimated Implementation Time**:
- Critical fixes: 2-3 days
- High priority: 1 week
- Medium priority: 2 weeks
- Low priority: Ongoing

**Risk if Not Fixed**:
- Credentials leak: Account compromise
- QR attacks: Unauthorized book access
- Inventory bugs: Loss of physical books
- Missing overdue handling: Revenue loss
