<!--formulaire pour ajouter un medicament, celui de detail-->
<script setup>
import { ref } from 'vue'

const nom = ref('')
const uniteEnStock = ref(1)
const quantiteParUnite = ref('Boîte de 30')
const imageURL = ref('')
// selecteur par defaut (1ere cat)
const categorieURL = ref('https://mini-projet-69jp.onrender.com/api/categories/1')

defineEmits(['eventAdd', 'eventDelete'])
</script>

<template>
<!-- v-on: submit.prevent interdit a la page de se recharger qd on clique sur ajouter -->
  <form style="text-align: center;" v-on:submit.prevent="$emit('eventAdd', { nom, uniteEnStock, quantiteParUnite, imageURL, categorieURL })">
    <input v-model="nom" type="text" placeholder="Nom du médicament"  />
    <input v-model="uniteEnStock" type="number" placeholder="Quantité en stock" min="0"  />
    <input v-model="quantiteParUnite" type="text" placeholder="Forme (ex: Boîte de 30)" />
    <!--liste des catégories si on veut ajouter un mdc ds la BDD-->
    <select v-model="categorieURL" style="padding: 5px; border-radius: 5px; border: 1px solid #ccc;" >
      <option value="https://mini-projet-69jp.onrender.com/api/categories/1">Antalgiques et Antipyrétiques</option>
      <option value="https://mini-projet-69jp.onrender.com/api/categories/2">Anti-inflammatoires</option>
      <option value="https://mini-projet-69jp.onrender.com/api/categories/3">Antibiotiques</option>
      <option value="https://mini-projet-69jp.onrender.com/api/categories/4">Antihypertenseurs</option>
      <option value="https://mini-projet-69jp.onrender.com/api/categories/5">Antidiabétiques</option>
      <option value="https://mini-projet-69jp.onrender.com/api/categories/6">Antihistaminiques</option>
      <option value="https://mini-projet-69jp.onrender.com/api/categories/7">Vitamines et Compléments</option>
      <option value="https://mini-projet-69jp.onrender.com/api/categories/8">Médicaments Cardiovasculaires</option>
      <option value="https://mini-projet-69jp.onrender.com/api/categories/9">Médicaments Gastro-intestinaux</option>
      <option value="https://mini-projet-69jp.onrender.com/api/categories/10">Médicaments Respiratoires</option>
    </select>

    <div style="margin-top: 15px; display: flex; gap: 10px; justify-content: center;">
      <button type="submit" style="padding: 8px 15px; background-color: #64748b; color: white; border: none; border-radius: 5px; cursor: pointer;">Ajouter</button>
      <button type="button" @click="$emit('eventDelete')" style="padding: 8px 15px; background-color: #64748b; color: white; border: none; border-radius: 5px; cursor: pointer;">Supprimer</button>
    </div>
  </form>
</template>   
