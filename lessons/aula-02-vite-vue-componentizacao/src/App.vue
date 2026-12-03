<script setup>
import { ref } from 'vue'
import AppHeader from './components/AppHeader.vue'
import ProjectCard from './components/ProjectCard.vue'
import SuggestionForm from './components/SuggestionForm.vue'
import AppFooter from './components/AppFooter.vue'

const totalSugestoes = ref(0)
const totalInteresses = ref(0)
const ultimaSugestao = ref(null)

function registrarSugestao(sugestao) {
  totalSugestoes.value += 1
  ultimaSugestao.value = sugestao
}

function marcarInteresse() {
  totalInteresses.value += 1
}
</script>

<template>
  <div class="page-shell">
    <AppHeader />

    <main>
      <ProjectCard @interesse="marcarInteresse" />
      <p class="interest-total">Interesses nos cartões: {{ totalInteresses }}</p>

      <SuggestionForm @sugestao="registrarSugestao" />

      <section class="summary">
        <h2>Resumo das sugestões</h2>
        <p><strong>Total de sugestões:</strong> {{ totalSugestoes }}</p>
        <div v-if="ultimaSugestao">
          <h3>{{ ultimaSugestao.titulo }}</h3>
          <p>{{ ultimaSugestao.descricao }}</p>
        </div>
        <p v-else>Nenhuma sugestão registrada ainda.</p>
      </section>
    </main>

    <AppFooter />
  </div>
</template>

<style scoped>
.interest-total { margin: 12px 0; color: #316b47; font-weight: 700; }
.summary {
  margin-top: 24px;
  padding: 24px;
  border: 1px solid #d9e2dc;
  border-radius: 8px;
}
.summary h2 { margin-top: 0; color: #123d27; }
.summary h3 { margin-bottom: 8px; color: #005c2e; }
.summary p { line-height: 1.6; }
</style>
