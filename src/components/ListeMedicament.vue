<script setup>
import { ref, onMounted } from 'vue'

const medicaments = ref([])
const nouveauMedicament = ref({
  nom: '',
  uniteEnStock: 1,
  quantiteParUnite: 'Boîte de 30',
  imageURL: ''
})

const chargerMedicaments = () => {
  // URL API MEDIC
  const url = "https://springajax.herokuapp.com/api/medicaments"

  fetch(url)
    .then((response) => response.json())
    .then((dataJSON) => {
      console.log(dataJSON)
      
      if (dataJSON._embedded && dataJSON._embedded.medicaments) {
        medicaments.value = dataJSON._embedded.medicaments
      }
    })
    .catch((error) => console.log(error))
}

onMounted(() => {
  chargerMedicaments()
})

const ajouterMedicament = () => {
  const url = "https://springajax.herokuapp.com/api/medicaments"
  const fetchOptions = {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      nom: nouveauMedicament.value.nom,
      unitesEnStock: nouveauMedicament.value.uniteEnStock,
      quantiteParUnite: nouveauMedicament.value.quantiteParUnite,
      imageURL: nouveauMedicament.value.imageURL,
      
      prixUnitaire: 10.0,
      fournisseur: 1,
      unitesCommandees: 0,
      niveauDeReappro: 10,
      indisponible: false
    })
  }

  fetch(url, fetchOptions)
    .then((response) => response.json())
    .then((dataJSON) => {
      console.log("Médicament ajouté :", dataJSON)
      chargerMedicaments() // On recharge la liste après l'ajout
      // On réinitialise le formulaire
      nouveauMedicament.value = { nom: '', uniteEnStock: 1, quantiteParUnite: 'Boîte de 30', imageURL: '' }
    })
    .catch((error) => console.log(error))
}
</script>

<template>
  <div>
    <h2>Ajouter un Médicament</h2>
    <form @submit.prevent="ajouterMedicament">
      <input v-model="nouveauMedicament.nom" type="text" placeholder="Nom du médicament" required />
      <input v-model="nouveauMedicament.uniteEnStock" type="number" placeholder="Quantité en stock" required min="0" />
      <input v-model="nouveauMedicament.quantiteParUnite" type="text" placeholder="Forme (ex: Boîte de 30)" required />
      <input v-model="nouveauMedicament.imageURL" type="url" placeholder="URL de l'image (optionnel)" />
      <button type="submit">Ajouter</button>
    </form>

    <h2>Liste des Médicaments</h2>
    <ul>
      <li v-for="med in medicaments" :key="med.reference">
        {{ med.nom }} - Quantité : {{ med.unitesEnStock }}
      </li>
    </ul>
  </div>
</template>
