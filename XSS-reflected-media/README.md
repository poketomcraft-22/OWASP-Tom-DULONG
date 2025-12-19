Pour corriger cette faille, il faut utiliser une liste blanche (whitelist). Cela permet de s'assurer que seules les destinations pré-approuvées sont acceptées, bloquant ainsi toute tentative d'injection de script.

Code PHP sécurisé :
PHP

<?php
$allowed = ['facebook', 'twitter', 'instagram'];

if (in_array($_GET['site'], $allowed)) {
    header("Location: https://www." . $_GET['site'] . ".com");
} else {
    die("Redirection non autorisée.");
}
?>