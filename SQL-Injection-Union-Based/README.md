Pour corriger cette faille, il faut utiliser des requêtes préparées. Cela empêche l'interprétation des commandes SQL injectées dans l'URL.

Code PHP sécurisé :
PHP

<?php
$db = new PDO('mysql:host=localhost;dbname=born_to_sec', 'db_user', 'db_pass');

$query = $db->prepare("SELECT url * FROM links WHERE name = :site");
$query->execute(['site' => $_GET['site']]);

$result = $query->fetch();
if ($result) {
    header("Location: " . $result['url']);
}
?>