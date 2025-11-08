**Belajar Helper Laravel 10**

🛠️ 1. Buat File Helper
Buat file baru di dalam direktori app/Helpers atau bootstrap/helpers.php, tergantung preferensi struktur proyekmu.
Contoh 1:
 `app/Helpers/CustomHelper.php`
```php
<?php

if (!function_exists('formatPhone')) {
    function formatPhone($number)
    {
        // Contoh: ubah 08123456789 menjadi +628123456789
        return preg_replace('/^0/', '+62', $number);
    }
}

```

Contoh 2:

```php
<?php


if (!function_exists('formatPhone')) {
   function formatPhone($number)
   {
       // Contoh: ubah 08123456789 menjadi +628123456789
       return preg_replace('/^0/', '+62', $number);
   }
}
if (!function_exists('calculateAge')) {
   function calculateAge($birthDate)
   {
       $birthDate = new DateTime($birthDate);
       $today = new DateTime('today');
       $age = $birthDate->diff($today)->y;
       return $age;
   }
}
if (!function_exists('generateRandomString')) {
   function generateRandomString($length = 10)
   {
       $characters = '0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ';
       $randomString = '';
       for ($i = 0; $i < $length; $i++) {
           $randomString .= $characters[rand(0, strlen($characters) - 1)];
       }
       return $randomString;
   }
}


if (!function_exists('mask_email')) {
   function mask_email(string $email): string
   {
       [$local, $domain] = explode('@', $email);
       $local = strlen($local) > 2 ? substr($local, 0, 2) . str_repeat('*', max(0, strlen($local) - 2)) : str_repeat('*', strlen($local));
       return $local . '@' . $domain;
   }
}


if (!function_exists('maskPhone')) {
   function maskPhone(string $phone): string
   {
       // Remove any non-numeric characters
       $phone = preg_replace('/[^0-9]/', '', $phone);
      
       // Get the length of the number
       $length = strlen($phone);
      
       // If number is too short, return as is
       if ($length <= 4) {
           return $phone;
       }
      
       // Handle country code if exists (e.g., +62 or 62)
       $countryCode = '';
       if (substr($phone, 0, 2) === '62') {
           $countryCode = '62';
           $phone = substr($phone, 2);
           $length = strlen($phone);
       }
      
       // Show first 2 and last 2 digits, mask the rest
       $masked = substr($phone, 0, 2) . str_repeat('*', $length - 4) . substr($phone, -2);
      
       // Add back the country code if it existed
       return $countryCode ? $countryCode . $masked : $masked;
   }
}

```

📌 2. Daftarkan Helper di Composer
Agar helper dikenali otomatis, tambahkan file helper ke dalam autoload di composer.json.
Contoh:
```json
"autoload": {
    "files": [
        "app/Helpers/CustomHelper.php"
    ]
}

```

Setelah itu, jalankan:
```bash
composer dump-autoload

```

✅ 3. Gunakan Helper di Mana Saja
Setelah didaftarkan, kamu bisa langsung menggunakan fungsi helper seperti:
```php
$formatted = formatPhone('08123456789');
// Output: +628123456789

```


💡 Tips Tambahan
Gunakan function_exists() untuk mencegah duplikasi saat testing atau reloading.
Untuk helper yang lebih kompleks, pertimbangkan membuat Service Class atau menggunakan Laravel Macro.
Kamu juga bisa membuat helper multilingual atau berbasis konfigurasi jika dibutuhkan untuk dokumentasi atau stakeholder clarity.
