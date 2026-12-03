Ne pas toucher à CNAME
## Comment utiliser le le le le le ?
Le site est stocké dans une unique page parce que c’est plus simple à modifier sur tablette

- Créer une page: Créer un \<template> après la section \<main>. Lui donner un id="t_NOMDELAPAGE". Pour ajouter du js à la page, ajouter un \<script>. Pour ajouter du css, ajouter \<style>. Pas besoin de \<html>.
- Pour référencer une autre page: Créer un \<a>, lui donner la class="w" et le href correspondant à NOMDELAPAGE (l’ID du template sans le "t_")
- Pour ajouter du contenu à la page d’accueil: C’est le dernier template. Chaque sous-section doit être dans un div qui a un id commençant par "a_". L’ajouter dans la liste des liens en haut. Ne pas lui donner la classe "w" si il est sur la page d’accueil, mais il faut lui donner le href="./#ID_DU_DIV" avec le "a_"
Pour des exemples, regarder les exemples.
