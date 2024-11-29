1. Διορθώστε τον παρακάτω κώδικα έτσι ώστε το `index.php` να κάνει POST τη φόρμα στο `post.php`. (Αντικαταστίστε τα ???)
2. Προσθέστε και στα δύο αρχεία ένα πεδίο για το email (text input). Να εμφανίζονται σε διαφορετική γραμμή!
3. Προσθέστε ένα select input με επιλογές Male / Female

## index.php:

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