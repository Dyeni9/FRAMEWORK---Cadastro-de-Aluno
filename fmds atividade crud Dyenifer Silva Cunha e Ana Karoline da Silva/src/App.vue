<template>
  <div class="container">
    <h1>Cadastro de Alunos - UNEMAT</h1>
    
    <div class="header-info">
      <p class="total-count">Total de alunos: {{ alunos.length }}</p>
      <button @click="mostrarForm = !mostrarForm" class="btn-toggle">
        {{ mostrarForm ? 'Fechar Formulário' : '+ Novo Aluno' }}
      </button>
    </div>

    <div v-show="mostrarForm" class="form-container">
      <h2 v-if="editandoId === null">Cadastrar Aluno</h2>
      <h2 v-else>Editar Aluno</h2>

      <div class="inputs-group">
        <label>Nome:</label>
        <input v-model="nome" placeholder="Digite o nome" />
        
        <label>Matrícula:</label>
        <input v-model="matricula" placeholder="Digite a matrícula" />
        
        <label>Curso:</label>
        <input v-model="curso" placeholder="Ex: Sistemas de Informação" />
        
        <label class="checkbox-container">
          <input type="checkbox" v-model="ativo" /> 
          <span class="label-text">Aluno Ativo na Disciplina?</span>
        </label>
      </div>

      <div class="form-actions">
        <button @click="salvar" class="btn-save">Salvar Registro</button>
        <button @click="limparFormulario" class="btn-cancel">Cancelar</button>
      </div>
    </div>

    <hr />

    <div v-if="alunos.length > 0">
      <ul class="aluno-lista">
        <li v-for="(aluno, index) in alunos" :key="aluno.id" class="aluno-card">
          <div class="aluno-detalhes">
            <span class="posicao">#{{ index + 1 }}</span>
            <p><strong>Nome:</strong> {{ aluno.nome }}</p>
            <p><strong>Matrícula:</strong> {{ aluno.matricula }}</p>
            <p><strong>Curso:</strong> {{ aluno.curso }}</p>
            <p><strong>Status:</strong> <span class="status-bold">{{ aluno.ativo ? 'Ativo' : 'Inativo' }}</span></p>
          </div>
          
          <div class="card-actions">
            <button @click="prepararEdicao(aluno)" class="btn-edit">Editar</button>
            <button @click="excluir(aluno.id)" class="btn-delete">Excluir</button>
          </div>
        </li>
      </ul>
    </div>
    <p v-else class="empty-msg">Nenhum aluno cadastrado ainda. Cadastre o primeiro!</p>
  </div>
</template>

<script setup>
import { ref } from 'vue';

// Estados reativos
const alunos = ref([]); 
const mostrarForm = ref(false);
const editandoId = ref(null); 

// Campos do formulário
const nome = ref('');
const matricula = ref('');
const curso = ref('');
const ativo = ref(true);

function salvar() {
  if (nome.value.trim() === '' || matricula.value.trim() === '') {
    alert("Por favor, preencha o nome e a matrícula!");
    return;
  }

  if (editandoId.value === null) {
    // Adicionar novo
    alunos.value.push({
      id: Date.now(),
      nome: nome.value,
      matricula: matricula.value,
      curso: curso.value,
      ativo: ativo.value
    });
  } else {
    // Atualizar existente
    const index = alunos.value.findIndex(a => a.id === editandoId.value);
    if (index !== -1) {
      alunos.value[index] = {
        id: editandoId.value,
        nome: nome.value,
        matricula: matricula.value,
        curso: curso.value,
        ativo: ativo.value
      };
    }
  }
  limparFormulario();
}

function prepararEdicao(aluno) {
  editandoId.value = aluno.id;
  nome.value = aluno.nome;
  matricula.value = aluno.matricula;
  curso.value = aluno.curso;
  ativo.value = aluno.ativo;
  mostrarForm.value = true;
}

function excluir(id) {
  if (confirm("Tem certeza que deseja remover este aluno?")) {
    alunos.value = alunos.value.filter(aluno => aluno.id !== id);
  }
}

function limparFormulario() {
  nome.value = '';
  matricula.value = '';
  curso.value = '';
  ativo.value = true;
  editandoId.value = null;
  mostrarForm.value = false;
}
</script>

<style scoped>
/* Fundo Rosa e Estilo Personalizado */
.container { 
  font-family: 'Segoe UI', Roboto, sans-serif; 
  padding: 40px 20px; 
  max-width: 850px; 
  margin: auto; 
  background-color: #ffc1e3; /* Rosa mais vibrante */
  min-height: 100vh;
  color: #000; /* Texto geral em preto */
}

h1 { color: #880e4f; text-align: center; font-weight: 800; text-transform: uppercase; margin-bottom: 30px; }

.header-info { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; }
.total-count { font-size: 1.2rem; font-weight: bold; color: #000; }

.btn-toggle { background-color: #ad1457; color: white; padding: 10px 20px; border-radius: 50px; font-weight: bold; border: none; cursor: pointer; }

.form-container { 
  background: white; 
  padding: 25px; 
  border-radius: 15px; 
  border: 3px solid #ad1457; 
  box-shadow: 5px 5px 15px rgba(0,0,0,0.1);
  margin-bottom: 30px;
}

.form-container h2 { color: #ad1457; margin-top: 0; }

.inputs-group label { display: block; font-weight: bold; margin: 10px 0 5px; color: #000; }
.inputs-group input[type="text"] { 
  width: 100%; 
  padding: 12px; 
  border: 2px solid #f48fb1; 
  border-radius: 8px; 
  font-size: 1rem; 
  color: #000;
}

.checkbox-container { display: flex; align-items: center; gap: 10px; margin-top: 15px; cursor: pointer; }
.label-text { font-weight: bold; color: #000; }

.form-actions { margin-top: 20px; display: flex; gap: 10px; }
.btn-save { background-color: #2e7d32; color: white; flex: 2; padding: 12px; border-radius: 8px; font-weight: bold; border: none; cursor: pointer; }
.btn-cancel { background-color: #d32f2f; color: white; flex: 1; padding: 12px; border-radius: 8px; font-weight: bold; border: none; cursor: pointer; }

hr { border: 0; height: 2px; background: #ad1457; margin: 40px 0; opacity: 0.3; }

/* Lista de Alunos Nitida e Legivel */
.aluno-lista { padding: 0; list-style: none; }
.aluno-card { 
  background: white; 
  border-radius: 12px; 
  padding: 20px; 
  margin-bottom: 20px; 
  display: flex; 
  justify-content: space-between; 
  align-items: center;
  border-left: 10px solid #ad1457;
  box-shadow: 3px 3px 10px rgba(0,0,0,0.1);
}

.aluno-detalhes p { margin: 4px 0; font-size: 1.05rem; color: #000; }
.posicao { background: #ad1457; color: white; padding: 2px 8px; border-radius: 4px; font-size: 0.9rem; font-weight: bold; }

/* Status Ativo/Inativo em Preto Bem Nitido */
.status-bold { 
  color: #000; 
  font-weight: 900; 
  text-decoration: underline;
  text-transform: uppercase;
}

.card-actions { display: flex; flex-direction: column; gap: 8px; }
.btn-edit { background-color: #f9a825; color: black; padding: 8px 15px; border-radius: 6px; border: none; font-weight: bold; cursor: pointer; }
.btn-delete { background-color: #c62828; color: white; padding: 8px 15px; border-radius: 6px; border: none; font-weight: bold; cursor: pointer; }

.empty-msg { text-align: center; font-size: 1.2rem; font-weight: bold; color: #880e4f; margin-top: 40px; }

button:hover { filter: brightness(1.2); transition: 0.2s; }
</style>