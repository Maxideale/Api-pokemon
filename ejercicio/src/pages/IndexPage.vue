<template>
  <div class="q-pa-md fondo-imagen">
    <q-form @submit="onSubmit" @reset="onReset" class="q-gutter-md flex flex-row">
      <div class="flex flex-col flex-grow">
        <div class="flex flex-grow gap-2">
          <q-input
            class="flex-grow max-w-[400px]"
            filled
            v-model="name"
            label="Nombre del Pokemon"
            :maxlength="16"
            :rules="[
              (val) =>
                (val && val.length > 3) || 'El nombre del pokemon debe tener mas de 3 letras',
              (val) => /^[A-Za-z]+$/.test(val) || 'El nombre solo puede contener letras',
            ]"
          />
          <q-select
            class="flex-grow sm:max-w-[200px]"
            filled
            v-model="cantidad"
            :options="opciones"
            label="Cantidad de Pokemones"
            :rules="[(val) => val !== null || 'Debes seleccionar una cantidad de pokemones']"
          />
        </div>

        <q-pagination
          class="flex justify-center"
          v-model="current"
          :max="totalPage"
          direction-links
          flat
          color="grey"
          active-color="primary"
        />
      </div>
      <div class="flex flex-col gap-2 w-full md:w-fit">
        <q-btn label="Submit" type="submit" color="primary" :loading="loading" />
        <q-btn label="Reset" type="reset" color="primary" outline />
      </div>
    </q-form>
    <!-- CARDS POKEMON -->
    <div class="pokemon-cards-container q-gutter-md row q-mt-md w-full">
      <q-card
        v-for="pokemon in pokemonData"
        :key="pokemon?.name"
        class="my-card col-12 col-sm-6 col-md-4 col-lg-3"
        flat
        bordered
      >
        <q-card-section class="text-center">
          <div class="pokemon-name">{{ capitalize(pokemon.name) }}</div>
        </q-card-section>
      </q-card>
    </div>
  </div>
</template>

<script lang="ts">
import axios from 'axios';
import { useQuasar } from 'quasar';
import { ref } from 'vue';

export default {
  setup() {
    const $q = useQuasar();

    const name = ref(null);
    const cantidad = ref(10);
    const opciones = [10, 25, 50, 100];
    const current = ref<number>(1);
    const totalPage = ref<number>(1);

    const pokemonData = ref(null);
    const loading = ref(false);
    const error = ref(null);

    async function fetchPokemon() {
      loading.value = true;
      error.value = null;
      try {
        const response = await axios.get(
          `https://pokeapi.co/api/v2/pokemon/?offset=${cantidad.value * current.value}&limit=${cantidad.value}`,
        );

        pokemonData.value = response.data.results;
        totalPage.value = response.data.count / (cantidad.value ? cantidad.value : 1);
        $q.notify({
          color: 'green-4',
          textColor: 'white',
          icon: 'cloud_done',
          message: 'Pokemones obtenidos correctamente',
        });
      } catch {
        $q.notify({
          color: 'red-5',
          textColor: 'white',
          icon: 'error',
          message: 'Error al cargar el pokemon',
        });
      } finally {
        loading.value = false;
      }
    }

    return {
      name,
      cantidad,
      opciones,
      current,
      totalPage,
      loading,
      pokemonData,

      capitalize(str: string) {
        return str.charAt(0).toUpperCase() + str.slice(1);
      },
      async onSubmit() {
        await fetchPokemon();
        $q.notify({
          color: 'green-4',
          textColor: 'white',
          icon: 'cloud_done',
          message: 'Submitted',
        });
      },

      onReset() {
        name.value = null;
        cantidad.value = 10;
      },
    };
  },
};
</script>

<style scoped>
.fondo-imagen {
  /* Imagen de fondo */
  background-image: url('/pika.jpg');
  background-size: cover; /* que cubra todo */
  background-position: center; /* centrado */
  background-repeat: no-repeat; /* sin repetición */

  /* Para que el div tenga mínimo altura visible */
  min-height: 100vh;
  /* Opcional: para que el contenido se vea legible, podés poner un fondo semi-transparente */
  /* background-color: rgba(255,255,255,0.8); */
}

.pokemon-cards-container {
  margin-top: 20px;
}

.my-card {
  cursor: pointer;
  background: #ffeb3b; /* amarillo */
  color: #0d47a1; /* azul */
  border-radius: 12px;
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease;
}

.my-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.3);
}

.pokemon-img {
  width: 100%;
  max-width: 150px;
  margin: 0 auto;
  padding-top: 10px;
  display: block;
}

.pokemon-name {
  font-weight: 700;
  font-size: 1.2rem;
  text-transform: capitalize;
  text-align: center;
}
</style>
