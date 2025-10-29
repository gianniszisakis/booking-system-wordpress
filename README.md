# booking-system-wordpress
Booking system with calendar, fields, verification email and details of instructor, reminder email, after meeting email, pass new appointment to google sheets

## Plugins

- Snippets
- Easy Appointments

## Settings of Easy Appointments

At settings --> mail notifications we define the e-mails that we want to sent to customer:

- Pending --> sent email to customer when book a new appointment
- Confirmed --> sent email when admin click confirm in the email of the new appointment
- Cancelled --> user receive email when admin cancel the appointment
- Admin --> the format of the email that admin will receive

---

## Snippets!

- Sent reminder to user one day before appointment

```php
<?php
// --- DAILY REMINDER EMAILS FOR EASY APPOINTMENTS WITH WORKER ZOOM LINK ---
add_action('ea_send_reminder_emails', 'ea_custom_send_reminder_emails');

function ea_custom_send_reminder_emails() {
    global $wpdb;

    $appointments_table = $wpdb->prefix . 'ea_appointments';
    $customers_table    = $wpdb->prefix . 'ea_customers';
    $staff_table        = $wpdb->prefix . 'ea_staff';

    $reminder_days_before = 1; 
    $today = current_time('Y-m-d');
    $reminder_date = date('Y-m-d', strtotime("+$reminder_days_before days", strtotime($today)));

    error_log("EA DEBUG: Cron ran at " . current_time('mysql') . " - Looking for date $reminder_date");

    // Get pending appointments with customer and staff info
    $appointments = $wpdb->get_results(
        $wpdb->prepare(
            "SELECT a.id, a.date, a.start, a.end, a.status,
                    c.name AS customer_name, c.email AS customer_email, c.mobile AS customer_mobile,
                    s.name AS worker_name, s.phone AS zoom_link
             FROM $appointments_table a
             JOIN $customers_table c ON a.customer_id = c.id
             JOIN $staff_table s ON a.worker = s.id
             WHERE DATE(a.date) = %s AND a.status = 'pending'",
            $reminder_date
        )
    );

    error_log("EA DEBUG: Found " . count($appointments) . " appointments");

    foreach ($appointments as $appt) {
        $subject = "Friendly Reminder – Your Upcoming Greek Lesson";
        $message = "Γεια σας, {$appt->customer_name} hello!,\n\n"
                 . "This is a friendly reminder about your upcoming Greek trial lesson, scheduled for {$appt->date} {$appt->start} - {$appt->end} (Greece Time).\n" 
                 . "Your teacher should have already sent you an email to join your class.\n\n"
			     . "Feel free to reply directly to that email if you have any questions.\n\n"
				 . "If you can’t find the email from your teacher, please check your spam or junk folder — sometimes it hides there!\n\n"
				 . "In case you cannot attend and wish to reschedule your lesson, you can always reply directly to your teacher to arrange a new time.\n\n"
                 . "Join your Zoom meeting here:\n{$appt->zoom_link}\n\n"
                 . "We look forward to seeing you soon!\n\n"
				 . "Warm regards,\n"
				 . "The Greek My Mind Team\n";
        
        if (!empty($appt->customer_email)) {
            wp_mail($appt->customer_email, $subject, $message);
        } else {
            error_log("EA DEBUG: Appointment ID {$appt->id} has no customer email!");
        }
    }
}

```
- Add appointment to Google Sheet

```php
<?php
// Load Google API PHP Client
require_once WP_CONTENT_DIR . '/google-api-client/vendor/autoload.php';

// Hook into Easy Appointments new booking events
add_action('ea_new_app', 'ea_add_appointment_to_google_sheet', 10, 1);
//add_action('ea_new_app_from_customer', 'ea_add_appointment_to_google_sheet', 10, 1);

function ea_add_appointment_to_google_sheet($appointment_id) {
    global $wpdb;

    error_log("EA → Triggered for new appointment ID: $appointment_id");

    // Table names
    $appointments_table = $wpdb->prefix . 'ea_appointments';
    $fields_table       = $wpdb->prefix . 'ea_fields';
    $services_table     = $wpdb->prefix . 'ea_services';
    $locations_table    = $wpdb->prefix . 'ea_locations';
    $staff_table        = $wpdb->prefix . 'ea_staff';

    // Get appointment
    $appointment = $wpdb->get_row($wpdb->prepare("SELECT * FROM $appointments_table WHERE id = %d", $appointment_id));
    if (!$appointment) {
        error_log("EA → Appointment not found for ID $appointment_id");
        return;
    }

    // Related details
    $service  = $wpdb->get_row($wpdb->prepare("SELECT * FROM $services_table WHERE id = %d", $appointment->service));
    $location = $wpdb->get_row($wpdb->prepare("SELECT * FROM $locations_table WHERE id = %d", $appointment->location));
    $staff    = $wpdb->get_row($wpdb->prepare("SELECT * FROM $staff_table WHERE id = %d", $appointment->worker));

    // Get custom fields for this appointment
    $fields = $wpdb->get_results($wpdb->prepare("SELECT * FROM $fields_table WHERE app_id = %d", $appointment_id));
    $fields_map = [];
    foreach ($fields as $f) {
        $fields_map[$f->field_id] = (string) $f->value; // force scalar
    }

    // Authenticate with Google Sheets
    $client = new Google_Client();
    $key_path = WP_CONTENT_DIR . '/uploads/ea-google-sheets-key.json';
    if (!file_exists($key_path)) {
        error_log("EA → JSON key not found at: $key_path");
        return;
    }

    $client->setAuthConfig($key_path);
    $client->addScope(Google_Service_Sheets::SPREADSHEETS);
    $serviceSheets = new Google_Service_Sheets($client);

    $spreadsheetId = 'Add your spreadsheet ID';
    $range = 'Sheet1!A2:Z';

    // Prepare data row
    $row = [
        (string)$appointment->id,
        $service ? (string)$service->name : '',
        $location ? (string)$location->name : '',
        $staff ? (string)$staff->name : '',
        (string)$appointment->date,
        (string)$appointment->start,
        (string)$appointment->end,
        (string)$appointment->status,
        //(string)$appointment->user,
        (string)$appointment->price,
        (string)$appointment->ip,
        (string)$appointment->created,
    ];

    // Append all fields dynamically
foreach ($fields_map as $field_id => $value) {
    $row[] = (string) $value;
}

    $values = [$row]; // must be an array of arrays

    $body = new Google_Service_Sheets_ValueRange(['values' => $values]);
    $params = ['valueInputOption' => 'RAW'];

    try {
        $serviceSheets->spreadsheets_values->append($spreadsheetId, $range, $body, $params);
        error_log("✅ EA → Appointment #$appointment_id added to Google Sheet successfully!");
    } catch (Exception $e) {
        error_log("❌ EA → Google Sheets API error: " . $e->getMessage());
    }
}

```

- Delete all custom fields from DB (appointments)

```php
<?php
/**
 * Remove all Easy Appointments custom fields
 */
add_action('init', function() {
    global $wpdb;

    $meta_fields_table = $wpdb->prefix . 'ea_meta_fields';

    // Delete all custom fields
    $deleted = $wpdb->query("TRUNCATE TABLE $meta_fields_table");

    if ($deleted !== false) {
        error_log("🗑️ EA → All custom meta fields deleted successfully!");
    } else {
        error_log("⚠️ EA → Failed to delete custom meta fields.");
    }
});
```

- Log entries of ea table

```php
<?php
add_action('init', function() {
    global $wpdb;

    $meta_fields_table = $wpdb->prefix . 'ea_meta_fields';

    // Get all entries
    $meta_fields = $wpdb->get_results("SELECT * FROM $meta_fields_table");

    if ($meta_fields) {
        foreach ($meta_fields as $field) {
            error_log(print_r($field, true));
        }
        error_log("✅ Logged " . count($meta_fields) . " entries from ea_meta_fields.");
    } else {
        error_log("ℹ️ No entries found in ea_meta_fields.");
    }
});
```

- Delete custom field with ID

```php
<?php
add_action('init', function() {
    global $wpdb;

    $meta_fields_table = $wpdb->prefix . 'ea_meta_fields';
    $meta_field_id = 13; // ID of the field to delete

    $deleted = $wpdb->delete($meta_fields_table, ['id' => $meta_field_id]);

    if ($deleted !== false) {
        error_log("🗑️ EA → Meta field #$meta_field_id deleted successfully!");
    } else {
        error_log("⚠️ EA → Failed to delete meta field #$meta_field_id.");
    }
});
```

## Easy Appointments table names

```markdown
[21-Oct-2025 13:40:02 UTC] iIWtyib_ea_appointments
[21-Oct-2025 13:40:02 UTC] iIWtyib_ea_connections
[21-Oct-2025 13:40:02 UTC] iIWtyib_ea_customers
[21-Oct-2025 13:40:02 UTC] iIWtyib_ea_error_logs
[21-Oct-2025 13:40:02 UTC] iIWtyib_ea_fields
[21-Oct-2025 13:40:02 UTC] iIWtyib_ea_locations
[21-Oct-2025 13:40:02 UTC] iIWtyib_ea_meta_fields
[21-Oct-2025 13:40:02 UTC] iIWtyib_ea_options
[21-Oct-2025 13:40:02 UTC] iIWtyib_ea_services
[21-Oct-2025 13:40:02 UTC] iIWtyib_ea_staff
[21-Oct-2025 13:40:02 UTC] iIWtyib_ea_workers
```

## Instructions to connect Google Sheets and Easy Appointments

- 1️⃣ Set up Google Cloud & get your service account key (JSON file)
- 2️⃣ Install the Google API PHP client in WordPress

### Step 1. Go to Google Cloud Console

👉 https://console.cloud.google.com/

Make sure you’re logged into the Google account that owns the spreadsheet.

### Step 2. Create a new project

- Click “Select a project” → “New Project”
- Name it something like Easy Appointments Sheets
- Click Create

### Step 3. Enable the Google Sheets API

- In the top search bar, type “Google Sheets API”
- Click Enable

### Step 4. Create a Service Account

- In the left menu, go to IAM & Admin → Service Accounts → Create Service Account
- Give it a name, e.g. easy-appointments-sheets
- Click Create and Continue
- Grant it the role: Editor (or Sheets Editor)
- Click Continue → Done

### Step 5. Generate a JSON key

- Click your new Service Account
- Go to Keys → Add Key → Create New Key
- Choose JSON
- A file like easy-appointments-sheets-123abc.json will download automatically.

This is your service account key.

### Step 6. Share your Google Sheet with this account

- Open your target Google Sheet.
- Click Share.
- Add the service account email (it looks like your-service@project-id.iam.gserviceaccount.com)
- Give it Editor permission.
✅ This step is mandatory, or the script can’t write to the sheet.

## 🧩 2. INSTALL GOOGLE PHP CLIENT LIBRARY

In your WordPress server (via SSH or hosting file manager):

```markdown
cd wp-content
composer require google/apiclient:^2.12
```

This creates:

```markdown
wp-content/google-api-client/vendor/
```

If you don’t have SSH or Composer, you can:

- Download from https://github.com/googleapis/google-api-php-client
- Upload the vendor/ folder manually inside wp-content/google-api-client/

## 🗂️ 3. PLACE THE JSON KEY

Upload your downloaded JSON key file into:
```markdown
wp-content/uploads/ea-google-sheets-key.json
```
Make sure:
- The filename in your code matches exactly.
- File permissions allow reading by PHP (typically 644).

## ⚙️ 4. CONFIGURE YOUR CODE SNIPPET

Replace this line in your snippet:
```markdown
$spreadsheetId = 'Add your spreadsheet ID';
```
with your actual spreadsheet ID — it’s the long part of the Google Sheet URL:

```markdown
Example:
https://docs.google.com/spreadsheets/d/1AbCdEfG12345GHIJKLmnopQRstuVWXYZ/edit#gid=0
```
Spreadsheet ID → 1AbCdEfG12345GHIJKLmnopQRstuVWXYZ