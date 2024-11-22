### Απλοί πίνακες

```php
$a = ['alpha', 'beta', 'gama', 'delta'];

count($a);                   // Μέγεθος πίνακα
array_pop($a);               // Αφαιρεί το τελευταίο στοιχείο
array_shift($a);             // Αφαιρεί το πρώτο στοιχείο
array_push($a, 'epsilon');   // Προσθέτει στο τέλος. 
array_unshift($a, 'omega');  // Προσθέτει στην αρχή
array_slice($a, 1, 2);       // Υπο-πίνακας

$a[] = 'test';               // Shorthand for array_push()
```

### Loop through all values:

```php
foreach($a as $value) {
  echo $value;
}
```

### key-value arrays:

```php
$a = [
  10 => 'ten',
  20 => 'twenty',
  30 => 'thirty',
  40 => 'forty',
];

array_keys($a);    // Λίστα με τα keys
array_values($a);  // Λίστα με values

// Loop through all key-values:
foreach($a as $key => $value) {
  echo $value;
}
```