# 🐘 PHP + MySQL Setup for Hostinger Shared Hosting

Since Hostinger shared hosting supports PHP + MySQL, here's how to add a simple database backend for your forms.

---

## 📋 What This Gives You

✅ **Database storage** - All bookings stored in MySQL database  
✅ **Email notifications** - Automatic emails when forms submitted  
✅ **Admin access** - Simple PHP page to view bookings  
✅ **Works on shared hosting** - No Node.js needed  
✅ **Simple to manage** - Just PHP files, no complex setup  

---

## 📁 Files to Create

### 1. Database Configuration (`config.php`)
```php
<?php
// Database configuration
$servername = "localhost";
$username = "your_db_username";  // Hostinger gives you this
$password = "your_db_password";  // Hostinger gives you this
$dbname = "your_database_name";  // Usually your username + _db1

// Create connection
$conn = new mysqli($servername, $username, $password, $dbname);

// Check connection
if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}
?>
```

### 2. Booking Form Handler (`process_booking.php`)
```php
<?php
include 'config.php';

if ($_SERVER["REQUEST_METHOD"] == "POST") {
    // Get form data
    $firstName = $_POST['firstName'];
    $lastName = $_POST['lastName'];
    $email = $_POST['email'];
    $phone = $_POST['phone'];
    $country = $_POST['country'];
    $nationality = $_POST['nationality'];
    $packageType = $_POST['packageType'];
    $tourOption = $_POST['tourOption'];
    $startDate = $_POST['startDate'];
    $duration = $_POST['duration'];
    $participants = $_POST['participants'];
    $accommodationType = $_POST['accommodationType'];
    $dietaryRequirements = $_POST['dietaryRequirements'];
    $specialActivities = $_POST['specialActivities'];
    $additionalNotes = $_POST['additionalNotes'];

    // Insert into database
    $sql = "INSERT INTO bookings (first_name, last_name, email, phone, country, nationality,
            package_type, tour_option, start_date, duration, participants, accommodation_type,
            dietary_requirements, special_activities, additional_notes, submission_date)
            VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, NOW())";

    $stmt = $conn->prepare($sql);
    $stmt->bind_param("sssssssssissssss", $firstName, $lastName, $email, $phone, $country,
                     $nationality, $packageType, $tourOption, $startDate, $duration,
                     $participants, $accommodationType, $dietaryRequirements,
                     $specialActivities, $additionalNotes);

    if ($stmt->execute()) {
        // Send email notification
        $to = "your@email.com";
        $subject = "New Booking Submission - Frera Safaris";
        $message = "New booking received:\n\n" .
                  "Name: $firstName $lastName\n" .
                  "Email: $email\n" .
                  "Phone: $phone\n" .
                  "Package: $packageType\n" .
                  "Tour: $tourOption\n" .
                  "Date: $startDate\n" .
                  "Duration: $duration days\n" .
                  "Participants: $participants\n\n" .
                  "Check admin panel for full details.";

        mail($to, $subject, $message);

        // Redirect to thank you page
        header("Location: booking_success.html");
        exit();
    } else {
        echo "Error: " . $sql . "<br>" . $conn->error;
    }

    $stmt->close();
}

$conn->close();
?>
```

### 3. Newsletter Handler (`process_newsletter.php`)
```php
<?php
include 'config.php';

if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $email = $_POST['email'];

    // Check if email already exists
    $check_sql = "SELECT id FROM newsletter WHERE email = ?";
    $check_stmt = $conn->prepare($check_sql);
    $check_stmt->bind_param("s", $email);
    $check_stmt->execute();
    $check_stmt->store_result();

    if ($check_stmt->num_rows > 0) {
        // Email already subscribed
        header("Location: newsletter_already.html");
        exit();
    }

    // Insert new subscriber
    $sql = "INSERT INTO newsletter (email, subscription_date) VALUES (?, NOW())";
    $stmt = $conn->prepare($sql);
    $stmt->bind_param("s", $email);

    if ($stmt->execute()) {
        // Send confirmation email
        $to = $email;
        $subject = "Welcome to Frera Safaris Newsletter!";
        $message = "Thank you for subscribing to our newsletter!\n\n" .
                  "You'll receive updates about our latest tours and special offers.\n\n" .
                  "Best regards,\nFrera Safaris Team";

        mail($to, $subject, $message);

        header("Location: newsletter_success.html");
        exit();
    } else {
        echo "Error: " . $sql . "<br>" . $conn->error;
    }

    $stmt->close();
    $check_stmt->close();
}

$conn->close();
?>
```

### 4. Admin Panel (`admin.php`)
```php
<?php
include 'config.php';

// Simple authentication (change password!)
$admin_password = "your_admin_password"; // CHANGE THIS!

if (!isset($_GET['password']) || $_GET['password'] !== $admin_password) {
    ?>
    <form method="GET">
        <label>Admin Password:</label>
        <input type="password" name="password">
        <button type="submit">Login</button>
    </form>
    <?php
    exit();
}

// Display bookings
$sql = "SELECT * FROM bookings ORDER BY submission_date DESC";
$result = $conn->query($sql);

echo "<h1>Frera Safaris - Booking Submissions</h1>";
echo "<table border='1'>";
echo "<tr><th>ID</th><th>Name</th><th>Email</th><th>Phone</th><th>Package</th><th>Date</th><th>Submitted</th></tr>";

if ($result->num_rows > 0) {
    while($row = $result->fetch_assoc()) {
        echo "<tr>";
        echo "<td>" . $row["id"] . "</td>";
        echo "<td>" . $row["first_name"] . " " . $row["last_name"] . "</td>";
        echo "<td>" . $row["email"] . "</td>";
        echo "<td>" . $row["phone"] . "</td>";
        echo "<td>" . $row["package_type"] . "</td>";
        echo "<td>" . $row["start_date"] . "</td>";
        echo "<td>" . $row["submission_date"] . "</td>";
        echo "</tr>";
    }
} else {
    echo "<tr><td colspan='7'>No bookings yet</td></tr>";
}
echo "</table>";

$conn->close();
?>
```

---

## 🗄️ Database Setup (MySQL)

### Create Database Tables

Run this SQL in Hostinger's phpMyAdmin:

```sql
-- Create bookings table
CREATE TABLE bookings (
    id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL,
    phone VARCHAR(20) NOT NULL,
    country VARCHAR(100),
    nationality VARCHAR(100),
    package_type VARCHAR(100),
    tour_option VARCHAR(255),
    start_date DATE,
    duration INT,
    participants INT,
    accommodation_type VARCHAR(100),
    dietary_requirements TEXT,
    special_activities TEXT,
    additional_notes TEXT,
    submission_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Create newsletter table
CREATE TABLE newsletter (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    subscription_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 🔧 Setup Steps

### Step 1: Get Database Credentials (5 min)
1. Log in to Hostinger hPanel
2. Go to **Databases** → **MySQL Databases**
3. Create new database (if needed)
4. Note down:
   - Database name
   - Username
   - Password

### Step 2: Create PHP Files (10 min)
1. Create the 4 PHP files above
2. Update `config.php` with your database credentials
3. Update email addresses in the PHP files

### Step 3: Update HTML Forms (2 min)
**booking.html:**
```html
<form id="bookingForm" method="POST" action="process_booking.php" name="booking">
```

**index.html:**
```html
<form class="newsletter-form" method="POST" action="process_newsletter.php" name="newsletter">
```

### Step 4: Upload Files (5 min)
Upload all files including the new PHP files to Hostinger.

### Step 5: Test (5 min)
1. Submit booking form
2. Check if data appears in database
3. Check if you receive email
4. Access admin.php?password=your_password

---

## 📧 Email Configuration

Hostinger shared hosting supports PHP `mail()` function. For better reliability, you can:
- Use Hostinger's email service
- Set up SMTP (advanced)

---

## 🔐 Security Notes

- Change the admin password in `admin.php`
- Don't share your database credentials
- Consider adding CAPTCHA to prevent spam
- Regularly backup your database

---

## 💰 Cost

- **Hostinger Shared Hosting**: $2-5/month
- **Database**: Included with hosting
- **No additional services needed**

---

## 🎯 Result

You get:
✅ **Database storage** - All bookings in MySQL  
✅ **Email notifications** - Automatic emails  
✅ **Admin panel** - View bookings at yoursite.com/admin.php  
✅ **Simple management** - No complex backend needed  

Perfect for shared hosting! 🚀
