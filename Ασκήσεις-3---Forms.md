1. Διορθώστε τον παρακάτω κώδικα έτσι ώστε το `form.php` να κάνει POST τη φόρμα στο `post.php`. (Αντικαταστίστε τα "???")

## form.php:

```html
<html>
<body>

<form action="???" method="POST">
  Όνομα: <input type="text" name="name"><br>
  <input type="submit">
</form>

</body>
</html>
```

## post.php:

```php
<?php
  echo $_POST["name"];
?>
```

2. Ανοίξτε το Dev Tools το Chrome: `Menu > More Tools > Developer Tools`. Μεταβείτε στο tab "Network". Καταχωρίστε την φόρμα και ελέγξτε το request. Που εμφανίζεται το περιεχόμενο της φόρμας?
3. Προσθέστε και στα δύο αρχεία ένα πεδίο για το password (text input). Να εμφανίζονται σε διαφορετική γραμμή.
4. Προσθέστε ένα select input με επιλογές Male / Female
5. Αν το password έχει την τιμή "secret", τότε το `post.php` να εμφανίζει μία επικεφαλίδα `<H1>` με κείμενο "Επιτυχής σύνδεση", αλλιώς "Λάθος κωδικός"
6. Τροποποιήστε την μέθοδο αποστολής από `POST` σε `GET` (χρησιμοποιήστε αντίστοιχα τον πίνακα `$_GET`). Καταχωρήστε την φόρμα. Πώς διαφέρει το POST από το GET?