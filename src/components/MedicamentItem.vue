<script setup>
import { ref } from 'vue'

const props = defineProps({
  medicament: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['addUnite', 'removeUnite', 'delete', 'update'])

const modeEdition = ref(false)
const medModifie = ref({ ...props.medicament })

const sauvegarder = () => {
  emit('update', medModifie.value)
  modeEdition.value = false
}
</script>

<template>
  <li class="medicament-card">
    <div v-if="!modeEdition" style="display: flex; align-items: center; gap: 15px;">
      <!-- Affichage de l'image si elle existe -->
      <img v-if="medicament.imageURL" :src="medicament.imageURL" alt="Photo" style="width: 50px; height: 50px; object-fit: cover; border-radius: 5px;" />
      <div v-else style="width: 50px; height: 50px; background-color: #eee; border-radius: 5px; display: flex; align-items: center; justify-content: center; font-size: 10px; color: #999;">Pas d'image</div>
      
      <div style="flex-grow: 1;">
        <strong>{{ medicament.nom }}</strong> - Stock : {{ medicament.unitesEnStock }} ({{ medicament.quantiteParUnite }})
      </div>

      <button @click="$emit('addUnite', medicament)">Livraison</button>
      <button @click="$emit('removeUnite', medicament)">Vente</button>
      <button @click="modeEdition = true">Modifier</button>
      <button @click="$emit('delete', medicament)" style="background-color: #ff4c4c; color: white; border: none; padding: 5px 10px; border-radius: 3px;">Supprimer</button>
    </div>
    
    <div v-else style="background-color: #ffffff; padding: 10px; margin-top: 5px;">
      <input v-model="medModifie.nom" type="text" placeholder="Nom" required/>
      <input v-model="medModifie.unitesEnStock" type="number" placeholder="Stock" required/>
      <input v-model="medModifie.quantiteParUnite" type="text" placeholder="Forme" required/>
      <input v-model="medModifie.imageURL" type="url" placeholder="URL Image" />
      <button @click="sauvegarder">Sauvegarder</button>
      <button @click="modeEdition = false">Annuler</button>
    </div>
  </li>
</template>

<style scoped>
.medicament-card {
  margin-bottom: 15px; 
  padding: 20px; 
  border-radius: 8px; 
  background-color: #ffffff; 
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05); 
  border: 1px solid #e1e8ed; 
  list-style-type: none; 
}
</style>
