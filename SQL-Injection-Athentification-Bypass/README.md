Pour corriger cette faille, il faut utiliser des requêtes préparées avec PDO. Cela garantit que l'entrée utilisateur est traitée comme du texte pur et non comme une commande logique SQL.

Code PHP sécurisé :
PHP

<?php
$db = new PDO('mysql:host=localhost;dbname=born_to_sec', 'db_user', 'db_pass');

$query = $db->prepare("SELECT * FROM links WHERE name = :site");
$query->execute(['site' => $_GET['site']]);

$result = $query->fetch();
?>