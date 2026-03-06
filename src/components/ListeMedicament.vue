<script setup>
import { ref, onMounted, computed, watch } from 'vue'
import FormMedicament from './FormMedicament.vue'
import MedicamentItem from './MedicamentItem.vue'

const medicaments = ref([])
const recherche = ref('')
const selectedCategorieUrl = ref('')
const showAddForm = ref(false)


const medicamentsFiltres = computed(() => {
  return medicaments.value.filter(med => 
    med.nom.toLowerCase().includes(recherche.value.toLowerCase())
  )
})

const chargerMedicaments = () => {
  // L'URL est soit la catégorie sélectionnée, soit l'URL de base pour tous les médicaments
  const url = selectedCategorieUrl.value || "https://springajax.herokuapp.com/api/medicaments"

  fetch(url)
    .then((response) => response.json())
    .then((dataJSON) => {
      console.log(dataJSON)
      
      if (dataJSON._embedded && dataJSON._embedded.medicaments) {
        medicaments.value = dataJSON._embedded.medicaments
      } else {
        medicaments.value = [] // Vide la liste s'il n'y a pas de médicaments dans cette catégorie
      }
    })
    .catch((error) => console.log(error))
}

watch(selectedCategorieUrl, () => {
  chargerMedicaments()
})

onMounted(() => {
  chargerMedicaments()
})

const ajouterMedicament = (medicament) => {
  const url = "https://springajax.herokuapp.com/api/medicaments"
  const fetchOptions = {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      nom: medicament.nom,
      unitesEnStock: medicament.uniteEnStock,
      quantiteParUnite: medicament.quantiteParUnite,
      imageURL: medicament.imageURL,
      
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
      chargerMedicaments() 
      showAddForm.value = false // Cache le formulaire après l'ajout
    })
    .catch((error) => console.log(error))
}

const ajouterUnite = (med) => {
  // L'URL exacte de l'entité est fournie par Spring Data REST via les hypermédias (_links)
  const url = med._links.self.href
  
  // On prépare l'objet avec la quantité incrémentée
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


const retirerUnite = (med) => {
  // L'URL exacte de l'entité est fournie par Spring Data REST via les hypermédias (_links)
  const url = med._links.self.href
  
  // On prépare l'objet avec la quantité incrémentée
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
    <!-- Section Filtres et Recherche (encadrée) -->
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
          <option value="https://springajax.herokuapp.com/api/categories/1/medicaments">Antalgiques et Antipyrétiques</option>
          <option value="https://springajax.herokuapp.com/api/categories/2/medicaments">Anti-inflammatoires</option>
          <option value="https://springajax.herokuapp.com/api/categories/3/medicaments">Antibiotiques</option>
          <option value="https://springajax.herokuapp.com/api/categories/4/medicaments">Antihypertenseurs</option>
          <option value="https://springajax.herokuapp.com/api/categories/5/medicaments">Antidiabétiques</option>
          <option value="https://springajax.herokuapp.com/api/categories/6/medicaments">Antihistaminiques</option>
          <option value="https://springajax.herokuapp.com/api/categories/7/medicaments">Vitamines et Compléments</option>
          <option value="https://springajax.herokuapp.com/api/categories/8/medicaments">Médicaments Cardiovasculaires</option>
          <option value="https://springajax.herokuapp.com/api/categories/9/medicaments">Médicaments Gastro-intestinaux</option>
          <option value="https://springajax.herokuapp.com/api/categories/10/medicaments">Médicaments Respiratoires</option>
        </select>
      </div>
    </div>

    <!-- Section Liste des médicaments (encadrée) -->
    <div style="padding: 20px; border-radius: 8px; background-color: #ffffff; box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05); border: 1px solid #e1e8ed;">
      <h3 style="margin-top: 0; color: #2c3e50; font-size: 1.1em; margin-bottom: 15px;"> Résultats</h3>
      
      <ul v-if="recherche || selectedCategorieUrl" style="max-height: 500px; overflow-y: auto; padding-right: 10px; list-style-type: none; padding-left: 0;">
        <MedicamentItem
          v-for="med in medicamentsFiltres"
          :key="med.reference"
          :medicament="med"
          @addUnite="ajouterUnite"
          @removeUnite="retirerUnite"
          @update="modifierMedicament"
          @delete="handlerDelete"
        />
        
        <!-- Message si aucun résultat trouvé -->
        <li v-if="medicamentsFiltres.length === 0" style="text-align: center; color: #94a3b8; padding: 20px;">
          Aucun médicament trouvé pour cette recherche.
        </li>
      </ul>

      <div v-else style="text-align: center; color: #94a3b8; padding: 30px;">
        
      </div>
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
