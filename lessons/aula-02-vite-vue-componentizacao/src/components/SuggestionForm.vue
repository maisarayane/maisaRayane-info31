<script setup>
import { ref } from 'vue'

const emit = defineEmits(['sugestao'])

const titulo = ref('')
const descricao = ref('')
const erroTitulo = ref('')
const erroDescricao = ref('')
const mensagem = ref('')

function limpar() {
  titulo.value = ''
  descricao.value = ''
  erroTitulo.value = ''
  erroDescricao.value = ''
  mensagem.value = ''
}

function registrar() {
  mensagem.value = ''
  erroTitulo.value = ''
  erroDescricao.value = ''

  const tituloLimpo = titulo.value.trim()
  const descricaoLimpa = descricao.value.trim()

  if (!tituloLimpo) {
    erroTitulo.value = 'Informe o título da sugestão.'
  } else if (tituloLimpo.length < 5 || tituloLimpo.length > 60) {
    erroTitulo.value = 'O título deve ter entre 5 e 60 caracteres.'
  }

  if (!descricaoLimpa) {
    erroDescricao.value = 'Informe a descrição da sugestão.'
  } else if (descricaoLimpa.length < 15 || descricaoLimpa.length > 300) {
    erroDescricao.value = 'A descrição deve ter entre 15 e 300 caracteres.'
  }

  if (erroTitulo.value || erroDescricao.value) return

  emit('sugestao', {
    titulo: tituloLimpo,
    descricao: descricaoLimpa,
  })

  limpar()
  mensagem.value = 'Sugestão registrada com sucesso!'
}
</script>

<template>
  <section class="suggestion-form">
    <h2>Enviar uma sugestão</h2>
    <p>Compartilhe uma ideia para melhorar nosso projeto.</p>

    <form @submit.prevent="registrar">
      <div class="field">
        <label for="titulo">Título</label>
        <input
          id="titulo"
          v-model="titulo"
          type="text"
          maxlength="60"
          placeholder="Digite o título da sugestão"
          @input="mensagem = ''"
        />
        <small v-if="erroTitulo" class="error">{{ erroTitulo }}</small>
      </div>

      <div class="field">
        <label for="descricao">Descrição</label>
        <textarea
          id="descricao"
          v-model="descricao"
          rows="5"
          maxlength="300"
          placeholder="Explique sua sugestão"
          @input="mensagem = ''"
        ></textarea>
        <small v-if="erroDescricao" class="error">{{ erroDescricao }}</small>
      </div>

      <div class="actions">
        <button type="submit">Registrar</button>
        <button class="clear-button" type="button" @click="limpar">Limpar</button>
      </div>
      <p v-if="mensagem" class="success" role="status">{{ mensagem }}</p>
    </form>
  </section>
</template>

<style scoped>
.suggestion-form {
  margin-top: 24px;
  padding: 24px;
  background: #f4f7f5;
  border-radius: 8px;
}
h2 { margin-top: 0; color: #123d27; }
.field { display: flex; flex-direction: column; gap: 7px; margin-top: 16px; }
label { font-weight: 700; }
input, textarea {
  width: 100%;
  padding: 11px 12px;
  font: inherit;
  border: 1px solid #aebdb3;
  border-radius: 4px;
}
textarea { resize: vertical; }
.actions { display: flex; gap: 10px; margin-top: 18px; }
button {
  padding: 11px 18px;
  color: white;
  font: inherit;
  font-weight: 700;
  background: #005c2e;
  border: 0;
  border-radius: 4px;
  cursor: pointer;
}
.clear-button { color: #234332; background: #dce7df; }
.error { color: #b42318; }
.success { color: #176b36; font-weight: 700; }
</style>
