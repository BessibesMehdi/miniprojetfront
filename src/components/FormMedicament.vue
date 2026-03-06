<script setup>
import { ref } from 'vue'

const nom = ref('')
const uniteEnStock = ref(1)
const quantiteParUnite = ref('Boîte de 30')
const imageURL = ref('')

defineEmits(['eventAdd', 'eventDelete'])
</script>

<template>

  <form style="text-align: center;" @submit.prevent="$emit('eventAdd', { nom, uniteEnStock, quantiteParUnite, imageURL })">
    <input v-model="nom" type="text" placeholder="Nom du médicament"  />
    <input v-model="uniteEnStock" type="number" placeholder="Quantité en stock"  />
    <input v-model="quantiteParUnite" type="text" placeholder="Forme (ex: Boîte de 30)" />
    <div style="margin-top: 15px; display: flex; gap: 10px; justify-content: center;">
      <button type="submit" style="padding: 8px 15px; background-color: #64748b; color: white; border: none; border-radius: 5px; cursor: pointer;">Ajouter</button>
      <button type="button" @click="$emit('eventDelete')" style="padding: 8px 15px; background-color: #64748b; color: white; border: none; border-radius: 5px; cursor: pointer;">Supprimer</button>
    </div>
  </form>
</template>
