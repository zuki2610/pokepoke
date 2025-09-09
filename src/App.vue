<template>
  <div class="container-fluid py-4">
    <div class="row justify-content-center mb-4">
      <div class="col-12 text-center">
        <h1 class="text-white mb-3">
          <i class="fas fa-search me-3"></i>
          Buscador de Pokémon
        </h1>
        <p class="text-white-50">Encuentra tu Pokémon favorito usando la PokeAPI</p>
      </div>
    </div>
    <div class="row justify-content-center">
      <div class="col-lg-8 col-md-10">
        <div class="search-container">
          <form @submit.prevent="searchPokemon" class="mb-4">
            <div class="row g-3 align-items-end">
              <div class="col-md-8">
                <label for="pokemonSearch" class="form-label text-white">
                  <i class="fas fa-pokemon me-2"></i>
                  Buscar Pokémon por nombre:
                </label>
                <input
                  type="text"
                  id="pokemonSearch"
                  v-model="searchTerm"
                  class="form-control form-control-lg"
                  :class="{ 'is-invalid': searchError }"
                  placeholder="Ej: pikachu, charizard, bulbasaur..."
                  @input="clearError"
                  @keyup.enter="searchPokemon"
                >
                <div v-if="searchError" class="invalid-feedback">
                  {{ searchError }}
                </div>
              </div>
              <div class="col-md-4">
                <button
                  type="submit"
                  class="btn btn-primary btn-lg w-100"
                  :disabled="isLoading || !isValidSearch"
                >
                  <i v-if="isLoading" class="fas fa-spinner fa-spin me-2"></i>
                  <i v-else class="fas fa-search me-2"></i>
                  {{ isLoading ? 'Buscando...' : 'Buscar' }}
                </button>
              </div>
            </div>
          </form>

          <div class="row">
            <div class="col-12">
              <div class="d-flex justify-content-between align-items-center mb-2">
                <p class="text-white mb-0">Búsquedas rápidas:</p>
                <button
                  @click="loadDefaultPokemon"
                  class="btn btn-outline-light btn-sm"
                  :disabled="isLoading"
                >
                  <i class="fas fa-refresh me-1"></i>
                  Recargar Pokémon
                </button>
              </div>
              <div class="d-flex flex-wrap gap-2">
                <button
                  v-for="quickSearch in quickSearches"
                  :key="quickSearch"
                  @click="quickSearchPokemon(quickSearch)"
                  class="btn btn-outline-light btn-sm"
                  :disabled="isLoading"
                >
                  {{ quickSearch }}
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="row justify-content-center">
      <div class="col-12">
        <div v-if="isLoading" class="text-center py-5">
          <div class="loading-spinner mx-auto mb-3"></div>
          <p class="text-white">Buscando Pokémon...</p>
        </div>

        <div v-else-if="!isLoading && searchPerformed && pokemonResults.length === 0" class="text-center py-5">
          <div class="alert alert-warning mx-auto" style="max-width: 500px;">
            <i class="fas fa-exclamation-triangle fa-2x mb-3"></i>
            <h4>¡Pokémon no encontrado!</h4>
            <p class="mb-0">El Pokémon que desea buscar no existe.</p>
            <small class="text-muted">Intenta con otro nombre o usa las búsquedas rápidas.</small>
          </div>
        </div>
        <div v-else-if="pokemonResults.length > 0" class="row g-4">
          <div
            v-for="pokemon in pokemonResults"
            :key="pokemon.id"
            class="col-lg-3 col-md-4 col-sm-6"
          >
            <transition name="fade">
              <div class="pokemon-flip-card" @click="flipCard(pokemon.id)">
                <div class="flip-card-inner" :class="{ 'flipped': flippedCards.includes(pokemon.id) }">
                  <div class="flip-card-front">
                    <div class="card">
                      <div class="card-body text-center d-flex flex-column justify-content-between">
                        <div>
                          <img
                            :src="pokemon.sprites.other['official-artwork']?.front_default || pokemon.sprites.front_default"
                            :alt="pokemon.name"
                            class="pokemon-image mb-3"
                            @error="handleImageError"
                          >
                          <h5 class="card-title text-capitalize">{{ pokemon.name }}</h5>
                          <p class="card-text text-muted">#{{ pokemon.id.toString().padStart(3, '0') }}</p>
                          
                          <div class="mb-3">
                            <span
                              v-for="type in pokemon.types"
                              :key="type.type.name"
                              class="type-badge me-1"
                              :style="{ backgroundColor: getTypeColor(type.type.name) }"
                            >
                              {{ type.type.name }}
                            </span>
                          </div>
                        </div>
                        
                        <div>
                          <small class="text-muted">
                            <i class="fas fa-hand-pointer me-1"></i>
                            Haz clic para voltear
                          </small>
                        </div>
                      </div>
                    </div>
                  </div>
                  <div class="flip-card-back">
                    <div class="card">
                      <div class="card-body d-flex flex-column justify-content-between">
                        <div>
                          <div class="text-center mb-3">
                            <h5 class="card-title text-capitalize">{{ pokemon.name }}</h5>
                            <p class="card-text text-muted">#{{ pokemon.id.toString().padStart(3, '0') }}</p>
                          </div>
                          
                          <div class="mb-3">
                            <div class="row text-center">
                              <div class="col-6">
                                <small class="text-muted">Altura</small>
                                <div class="fw-bold">{{ pokemon.height / 10 }}m</div>
                              </div>
                              <div class="col-6">
                                <small class="text-muted">Peso</small>
                                <div class="fw-bold">{{ pokemon.weight / 10 }}kg</div>
                              </div>
                            </div>
                          </div>

                          <div class="mb-3">
                            <h6 class="text-center mb-2">Estadísticas</h6>
                            <div v-for="stat in pokemon.stats.slice(0, 4)" :key="stat.stat.name" class="mb-1">
                              <div class="d-flex justify-content-between align-items-center">
                                <small class="text-capitalize">{{ getStatName(stat.stat.name) }}</small>
                                <small class="fw-bold">{{ stat.base_stat }}</small>
                              </div>
                              <div class="progress" style="height: 4px;">
                                <div
                                  class="progress-bar"
                                  :style="{ width: Math.min(stat.base_stat / 2, 100) + '%' }"
                                ></div>
                              </div>
                            </div>
                          </div>

                          <div class="text-center">
                            <div class="mb-2">
                              <span
                                v-for="type in pokemon.types"
                                :key="type.type.name"
                                class="type-badge me-1"
                                :style="{ backgroundColor: getTypeColor(type.type.name) }"
                              >
                                {{ type.type.name }}
                              </span>
                            </div>
                          </div>
                        </div>
                        
                        <div class="text-center">
                          <small class="text-muted">
                            <i class="fas fa-hand-pointer me-1"></i>
                            Haz clic para voltear
                          </small>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </transition>
          </div>
        </div>

        <div v-else-if="!searchPerformed && !isLoading" class="text-center py-5">
          <i class="fas fa-pokemon fa-4x text-white-50 mb-4"></i>
          <h3 class="text-white">¡Bienvenido al Buscador de Pokémon!</h3>
          <p class="text-white-50">Escribe el nombre de un Pokémon en el buscador para comenzar.</p>
        </div>
      </div>
    </div>
    <div class="modal fade" id="pokemonModal" tabindex="-1" aria-labelledby="pokemonModalLabel" aria-hidden="true">
      <div class="modal-dialog modal-lg">
        <div class="modal-content">
          <div class="modal-header">
            <h5 class="modal-title text-capitalize" id="pokemonModalLabel">
              {{ selectedPokemon?.name }}
            </h5>
            <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
          </div>
          <div class="modal-body" v-if="selectedPokemon">
            <div class="row">
              <div class="col-md-4 text-center">
                <img
                  :src="selectedPokemon.sprites.other['official-artwork']?.front_default || selectedPokemon.sprites.front_default"
                  :alt="selectedPokemon.name"
                  class="img-fluid mb-3"
                >
                <h6>ID: #{{ selectedPokemon.id }}</h6>
              </div>
              <div class="col-md-8">
                <h6>Información Básica</h6>
                <div class="row mb-3">
                  <div class="col-6">
                    <strong>Altura:</strong> {{ selectedPokemon.height / 10 }}m
                  </div>
                  <div class="col-6">
                    <strong>Peso:</strong> {{ selectedPokemon.weight / 10 }}kg
                  </div>
                </div>
                
                <h6>Tipos</h6>
                <div class="mb-3">
                  <span
                    v-for="type in selectedPokemon.types"
                    :key="type.type.name"
                    class="type-badge me-2"
                    :style="{ backgroundColor: getTypeColor(type.type.name) }"
                  >
                    {{ type.type.name }}
                  </span>
                </div>

                <h6>Estadísticas</h6>
                <div v-for="stat in selectedPokemon.stats" :key="stat.stat.name" class="mb-2">
                  <div class="d-flex justify-content-between">
                    <span class="text-capitalize">{{ getStatName(stat.stat.name) }}</span>
                    <span>{{ stat.base_stat }}</span>
                  </div>
                  <div class="progress" style="height: 8px;">
                    <div
                      class="progress-bar"
                      :style="{ width: Math.min(stat.base_stat / 2, 100) + '%' }"
                    ></div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios'

export default {
  name: 'App',
  data() {
    return {
      searchTerm: '',
      pokemonResults: [],
      selectedPokemon: null,
      isLoading: false,
      searchPerformed: false,
      searchError: '',
      quickSearches: ['pikachu', 'charizard', 'blastoise', 'venusaur', 'mewtwo', 'lucario'],
      flippedCards: []
    }
  },
  computed: {
    isValidSearch() {
      return this.searchTerm.trim().length >= 2
    }
  },
  methods: {
    async loadDefaultPokemon() {
      this.isLoading = true
      this.searchPerformed = true
      this.pokemonResults = []

      try {
        const pokemonIds = this.generateRandomIds(20, 151)
        const pokemonPromises = pokemonIds.map(id => this.fetchPokemon(id))
        const pokemonData = await Promise.all(pokemonPromises)
        this.pokemonResults = pokemonData.filter(pokemon => pokemon !== null)
      } catch (error) {
        console.error('Error loading default Pokemon:', error)
        this.pokemonResults = []
      } finally {
        this.isLoading = false
      }
    },

    generateRandomIds(count, max) {
      const ids = new Set()
      while (ids.size < count) {
        ids.add(Math.floor(Math.random() * max) + 1)
      }
      return Array.from(ids)
    },

    async fetchPokemon(id) {
      try {
        const response = await axios.get(`https://pokeapi.co/api/v2/pokemon/${id}`)
        return response.data
      } catch (error) {
        console.error(`Error fetching Pokemon ${id}:`, error)
        return null
      }
    },

    async searchPokemon() {
      if (!this.isValidSearch) {
        this.searchError = 'Por favor ingresa al menos 2 caracteres'
        return
      }

      this.isLoading = true
      this.searchPerformed = true
      this.searchError = ''
      this.pokemonResults = []
      this.flippedCards = []

      try {
        const response = await axios.get(`https://pokeapi.co/api/v2/pokemon/${this.searchTerm.toLowerCase().trim()}`)
        this.pokemonResults = [response.data]
      } catch (error) {
        console.error('Error searching Pokemon:', error)
        this.pokemonResults = []
        this.searchError = 'Pokémon no encontrado'
      } finally {
        this.isLoading = false
      }
    },

    async quickSearchPokemon(name) {
      this.searchTerm = name
      await this.searchPokemon()
    },

    clearError() {
      this.searchError = ''
    },

    showPokemonDetails(pokemon) {
      this.selectedPokemon = pokemon
      const modal = new bootstrap.Modal(document.getElementById('pokemonModal'))
      modal.show()
    },

    getTypeColor(type) {
      const colors = {
        normal: '#A8A878',
        fire: '#F08030',
        water: '#6890F0',
        electric: '#F8D030',
        grass: '#78C850',
        ice: '#98D8D8',
        fighting: '#C03028',
        poison: '#A040A0',
        ground: '#E0C068',
        flying: '#A890F0',
        psychic: '#F85888',
        bug: '#A8B820',
        rock: '#B8A038',
        ghost: '#705898',
        dragon: '#7038F8',
        dark: '#705848',
        steel: '#B8B8D0',
        fairy: '#EE99AC'
      }
      return colors[type] || '#68A090'
    },

    getStatName(statName) {
      const statNames = {
        'hp': 'HP',
        'attack': 'Ataque',
        'defense': 'Defensa',
        'special-attack': 'Ataque Especial',
        'special-defense': 'Defensa Especial',
        'speed': 'Velocidad'
      }
      return statNames[statName] || statName
    },

    handleImageError(event) {
      event.target.src = 'https://via.placeholder.com/120x120/cccccc/666666?text=Pokemon'
    },

    flipCard(pokemonId) {
      const index = this.flippedCards.indexOf(pokemonId)
      if (index > -1) {
        this.flippedCards.splice(index, 1)
      } else {
        this.flippedCards.push(pokemonId)
      }
    }
  },

  mounted() {
    this.loadDefaultPokemon()
  }
}
</script>
