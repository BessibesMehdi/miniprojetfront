<!--gerer et afficher la liste des medicaments-->
<script setup>
import { ref, onMounted, computed, watch } from 'vue'
import FormMedicament from './FormMedicament.vue'
import MedicamentItem from './MedicamentItem.vue'

//tableau 
const medicaments = ref([])
// vide
const recherche = ref('')
const selectedCategorieUrl = ref('')
// caché au debut
const showAddForm = ref(false)

// Computed: surveille la liste et la barre de recherche
const medicamentsFiltres = computed(() => {
  console.log (recherche.value)
  // filtre liste medicament
  const listeFiltree = medicaments.value.filter(med => 
  // si value correspond a la recherche
    med.nom.toLowerCase().includes(recherche.value.toLowerCase())
  )

  // tri par ordre alphabétique
  return listeFiltree.sort((a, b) => a.nom.localeCompare(b.nom))
})

// charge les medicaments depuis l'api
const chargerMedicaments = () => {
  // L'URL api backend
  const url = selectedCategorieUrl.value || "https://mini-projet-69jp.onrender.com/api/medicaments?size=200"

  fetch(url)
    .then((response) => response.json())
    .then((dataJSON) => {
      console.log(dataJSON)
      
      if (dataJSON._embedded && dataJSON._embedded.medicaments) {
        //embedded dans api backend
        medicaments.value = dataJSON._embedded.medicaments
      } else {
        medicaments.value = [] // vide si il n'y a pas
      }
    })
    .catch((error) => console.log(error))
}
//surveille si change url
watch(selectedCategorieUrl, () => {
  chargerMedicaments()
})
//affiche
onMounted(() => {
  chargerMedicaments()
})

//ajoute un medicament et si correct il recharge la liste
const ajouterMedicament = (medicament) => {
  const url = "https://mini-projet-69jp.onrender.com/api/medicaments"
  const fetchOptions = {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    // en JSON
    body: JSON.stringify({
      nom: medicament.nom,
      unitesEnStock: medicament.uniteEnStock,
      quantiteParUnite: medicament.quantiteParUnite,
      imageURL: medicament.imageURL,
      
      prixUnitaire: 10.0,
      fournisseur: 1,
      unitesCommandees: 0,
      niveauDeReappro: 10,
      indisponible: false,
      // La catégorie est maintenant choisie dynamiquement par l'utilisateur dans le select !
      categorie: medicament.categorieURL
    })
  }

  fetch(url, fetchOptions)
    .then((response) => response.json())
    .then((dataJSON) => {
      console.log("Médicament ajouté :", dataJSON)
      chargerMedicaments() 
      showAddForm.value = false // Cache le formulaire 
    })
    .catch((error) => console.log(error))
}
// ajoute +1
const ajouterUnite = (med) => {
  console.log(med.nom)
  // adresse exacte de l'entité
  const url = med._links.self.href
  
  // On prépare l'objet avec la quantité donnée
  const medMisAJour = { ...med, unitesEnStock: med.unitesEnStock + 1 }

  const fetchOptions = {
    method: 'PUT', // PUT remplace l'entité avec la nouvelle quantité
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(medMisAJour)
  }

  fetch(url, fetchOptions)
    .then((response) => response.json())
    .then((dataJSON) => {
      console.log("Quantité mise à jour :", dataJSON)
      chargerMedicaments() 
    })
    .catch((error) => console.log(error))
}

// retire -1
const retirerUnite = (med) => {
  console.log(med.nom)
  // si on l'a plus on peut plus le vendre
  if (med.unitesEnStock <= 0) return;
 
  const url = med._links.self.href
  
  
  const medMisAJour = { ...med, unitesEnStock: med.unitesEnStock - 1 }

  const fetchOptions = {
    method: 'PUT', // PUT remplace l'entité avec la nouvelle quantité
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(medMisAJour)
  }

  fetch(url, fetchOptions)
    .then((response) => response.json())
    .then((dataJSON) => {
      console.log("Quantité mise à jour :", dataJSON)
      chargerMedicaments() 
    })
    .catch((error) => console.log(error))
}



function modifierMedicament(medMisAJour) {
  const url = medMisAJour._links.self.href

  const fetchOptions = {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(medMisAJour)
  }

  fetch(url, fetchOptions)
    .then((response) => response.json())
    .then((dataJSON) => {
      console.log("Médicament modifié :", dataJSON)
      chargerMedicaments() 
    })
    .catch((error) => console.log(error))
}

function handlerDelete(med) {
  // on demande confirmation
  if (!window.confirm("Êtes-vous sûr de vouloir supprimer ce médicament ?")) {
    return; // si l'utilisateur clique sur annuler on arrête tout
  }

  const url = med._links.self.href

  const fetchOptions = {
    method: 'DELETE'
  }

  fetch(url, fetchOptions)
    .then((response) => {
      if (response.ok) {
        console.log("Médicament supprimé")
        chargerMedicaments()
      } else {
        console.error("Erreur lors de la suppression")
      }
    })
    .catch((error) => console.log(error))
}


</script>


<template>
  <div>
    <!-- PARTIE Filtres et Recherche -->
    <div style="margin-bottom: 25px; padding: 20px; border-radius: 8px; background-color: #ffffff; box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05); border: 1px solid #e1e8ed;">
      <h3 style="margin-top: 0; color: #2c3e50; font-size: 1.1em; margin-bottom: 15px;"> Rechercher </h3>
      <div style="display: flex; gap: 15px; flex-wrap: wrap;">
        <input 
          v-model="recherche" 
          type="text" 
          placeholder="Rechercher un médicament par nom..." 
          style="flex: 2; padding: 10px; min-width: 250px; border: 1px solid #ccc; border-radius: 6px; font-size: 1em;"
        />
        
        <select v-model="selectedCategorieUrl" style="flex: 1; padding: 10px; min-width: 200px; border: 1px solid #ccc; border-radius: 6px; font-size: 1em; background-color: white;">
          <option value="">Toutes les catégories</option>
          <option value="https://mini-projet-69jp.onrender.com/api/categories/1/medicaments">Antalgiques et Antipyrétiques</option>
          <option value="https://mini-projet-69jp.onrender.com/api/categories/2/medicaments">Anti-inflammatoires</option>
          <option value="https://mini-projet-69jp.onrender.com/api/categories/3/medicaments">Antibiotiques</option>
          <option value="https://mini-projet-69jp.onrender.com/api/categories/4/medicaments">Antihypertenseurs</option>
          <option value="https://mini-projet-69jp.onrender.com/api/categories/5/medicaments">Antidiabétiques</option>
          <option value="https://mini-projet-69jp.onrender.com/api/categories/6/medicaments">Antihistaminiques</option>
          <option value="https://mini-projet-69jp.onrender.com/api/categories/7/medicaments">Vitamines et Compléments</option>
          <option value="https://mini-projet-69jp.onrender.com/api/categories/8/medicaments">Médicaments Cardiovasculaires</option>
          <option value="https://mini-projet-69jp.onrender.com/api/categories/9/medicaments">Médicaments Gastro-intestinaux</option>
          <option value="https://mini-projet-69jp.onrender.com/api/categories/10/medicaments">Médicaments Respiratoires</option>
        </select>
      </div>
    </div>

    <!-- PARTIE Liste des médicaments -->
    <div style="padding: 20px; border-radius: 8px; background-color: #ffffff; box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05); border: 1px solid #e1e8ed;">
      <h3 style="margin-top: 0; color: #2c3e50; font-size: 1.1em; margin-bottom: 15px;"> Résultats</h3>
      
      <ul style="max-height: 500px; overflow-y: auto; padding-right: 10px; list-style-type: none; padding-left: 0;">
        <MedicamentItem
          v-for="med in medicamentsFiltres"
          :key="med.reference"
          :medicament="med"
          @addUnite="ajouterUnite"
          @removeUnite="retirerUnite"
          @update="modifierMedicament"
          @delete="handlerDelete"
        />
        
        <!-- Message si aucun médicament trouvé -->
        <li v-if="medicamentsFiltres.length === 0" style="text-align: center; color: #94a3b8; padding: 20px;">
          Aucun médicament trouvé à ce nom.
        </li>
      </ul>
    </div>
    
    <div style="margin-top: 40px; text-align: center;">
      <button 
        @click="showAddForm = !showAddForm" 
        style="padding: 12px 25px; background-color: #ffffff; color: #2c3e50; border: 2px solid ; border-radius: 8px; cursor: pointer; font-size: 16px; font-weight: bold; box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05); transition: all 0.2s;"
      >
         +
      </button>
      
      <div v-if="showAddForm" style="margin-top: 20px; text-align: left; padding: 30px; background: #ffffff; border-radius: 12px; box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);">
        <h2 style="text-align: center; color: #2c3e50; margin-top: 0; margin-bottom: 25px;">Détails</h2>
        <FormMedicament @eventAdd="ajouterMedicament" @eventDelete="handlerDelete" />
      </div>
    </div>
  </div>
</template>
