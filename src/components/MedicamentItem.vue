<!--affiche un medicament ( sans les photos)-->
<script setup>
import { ref } from 'vue'

const propriete = defineProps({
  medicament: {
    type: Object,
    required: true
  }
})
//envoie msg a Listemedicament.vue pr quil fasse le fetch de ce qu'il y a juste en bas
const emit = defineEmits(['addUnite', 'removeUnite', 'delete', 'update'])
// mode Modifier false ça reste normal true ça met le mode modif
const modeModifier = ref(false)
// medicament modifie, le ... fait un ctrl+a de toutes les propriété et {} une copie des propriété pr pas qu'on change l'original si on annule
const medModifie = ref({ ...propriete.medicament })


// Le bouton sauvegarder
const sauvegarder = () => {
  console.log(medModifie.value.nom)
  //EMIT: donne la nouvelle version du médicament à ListeMedicament pour l'API
  emit('update', medModifie.value)
  //On referme le formulaire MODIFIER pour revenir à l'affichage normal
  modeModifier.value = false
}
</script>

<template>
  <!--nom médic en gras et en haut + la dose 
    en bas le stock et le type de contenant -->

  <li class="medicament-case">
    <!-- div v-if et div v-else doivent jms etre séparer sinn erreur console-->
    <!--si il n'y a pas modeModifier affiche :-->
    <div v-if="!modeModifier" style="display: flex; align-items: center; gap: 15px;">
      <!-- Affichage de l'image si elle existe -->
      <img v-if="propriete.medicament.imageURL" :src="propriete.medicament.imageURL" alt="Photo" style="width: 50px; height: 50px; object-fit: cover; border-radius: 5px;" />
      <div v-else style="width: 50px; height: 50px; background-color: #eee; border-radius: 5px; display: flex; align-items: center; justify-content: center; font-size: 10px; color: #999;">Pas d'image</div>
      <div style="flex-grow: 1;">
        <strong>{{ propriete.medicament.nom }}</strong> <br>Stock : {{ propriete.medicament.unitesEnStock }} ({{ propriete.medicament.quantiteParUnite }})
      </div>

      <!--supprimer en rouge avec esthétique pcq sinon cela ressemble aux anciens sites de 1990-->
      <button v-on:click="$emit('addUnite', propriete.medicament)">Livraison</button>
      <button v-on:click="$emit('removeUnite', propriete.medicament)">Vente</button>
      <button v-on:click="modeModifier = true">Modifier</button>
      <button v-on:click="$emit('delete', propriete.medicament)" style="background-color: #ff4c4c; color: white; border: none; padding: 5px 10px; border-radius: 3px;">Supprimer</button>
    </div>

    <div v-else style="background-color: #ffffff; padding: 10px; margin-top: 5px;">
      <!--si la fonction modeModifier est activée ,affiche:-->
      <input v-model="medModifie.nom" type="text" placeholder="Nom" required/>
      <input v-model="medModifie.unitesEnStock" type="number" placeholder="Stock" min="0" required/>
      <input v-model="medModifie.quantiteParUnite" type="text" placeholder="Forme" required/>
      <input v-model="medModifie.imageURL" type="url" placeholder="URL Image" />
      <!-- @ raccourci v-on: -->
      <button @click="sauvegarder">Sauvegarder</button>
      <button @click="modeModifier = false">Annuler</button>
    </div>
  </li>
</template>

<style scoped>
.medicament-case {
  /* case blanche pr delimiter*/
  margin-bottom: 15px; 
  padding: 20px; 
  border-radius: 8px; 
  background-color: #ffffff; 
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.01); 
  border: 1px solid #e1e8ed; 
  list-style-type: none; 
}
</style>
