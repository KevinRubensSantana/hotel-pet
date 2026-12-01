<script setup>
import { onMounted, ref, watch } from 'vue';
import { RouterLink, useRoute, useRouter } from 'vue-router';

const API_URL = 'http://localhost:3000';
const route = useRoute();
const router = useRouter();

const fornecedor = ref({
  nome: '',
  razaoSocial: '',
  documento: '',
  telefone: '',
  tipoServico: '',
});

const erros = ref({
  nome: '',
  razaoSocial: '',
  documento: '',
  telefone: '',
  tipoServico: '',
});

const erroApi = ref('');
const tiposServico = ['Ração', 'Banho', 'Medicamentos', 'Utensílios', 'Outros'];

function validarCampo(campo) {
  if (!String(fornecedor.value[campo]).trim()) {
    erros.value[campo] = 'Ops, campo obrigatório. Por favor, preencha-o!';
    return false;
  }

  erros.value[campo] = '';
  return true;
}

function validarFormulario() {
  let valido = true;

  for (const campo of Object.keys(erros.value)) {
    if (!validarCampo(campo)) {
      valido = false;
    }
  }

  return valido;
}

async function carregarFornecedor() {
  if (!route.params.id) {
    return;
  }

  erroApi.value = '';

  try {
    const resposta = await fetch(`${API_URL}/fornecedores/${route.params.id}`);

    if (!resposta.ok) {
      throw new Error();
    }

    const dados = await resposta.json();
    fornecedor.value = {
      nome: dados.nome || '',
      razaoSocial: dados.razaoSocial || '',
      documento: dados.documento || '',
      telefone: dados.telefone || '',
      tipoServico: dados.tipoServico || '',
    };
  } catch {
    erroApi.value = 'Não foi possível carregar os dados do fornecedor.';
  }
}

async function salvarFornecedor() {
  erroApi.value = '';

  if (!validarFormulario()) {
    return;
  }

  const editando = Boolean(route.params.id);
  const url = editando
    ? `${API_URL}/fornecedores/${route.params.id}`
    : `${API_URL}/fornecedores`;

  try {
    const resposta = await fetch(url, {
      method: editando ? 'PUT' : 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        nome: fornecedor.value.nome.trim(),
        razaoSocial: fornecedor.value.razaoSocial.trim(),
        documento: fornecedor.value.documento.trim(),
        telefone: fornecedor.value.telefone.trim(),
        tipoServico: fornecedor.value.tipoServico,
      }),
    });

    if (!resposta.ok) {
      throw new Error();
    }

    const mensagem = editando
      ? 'Fornecedor atualizado com sucesso!'
      : 'Fornecedor cadastrado com sucesso!';

    router.push({ name: 'fornecedores', query: { sucesso: mensagem } });
  } catch {
    erroApi.value = editando
      ? 'Não foi possível atualizar o fornecedor.'
      : 'Não foi possível cadastrar o fornecedor.';
  }
}

watch(() => route.params.id, carregarFornecedor, { immediate: true });

onMounted(carregarFornecedor);
</script>

<template>
  <div class="page-shell">
    <header class="page-header">
      <div>
        <h1>{{ route.params.id ? 'Editar Fornecedor' : 'Cadastrar Fornecedor' }}</h1>
        <p>Preencha os dados do fornecedor.</p>
      </div>

      <RouterLink class="btn btn-outline-primary back-button" :to="{ name: 'fornecedores' }">
        ← Voltar
      </RouterLink>
    </header>

    <div v-if="erroApi" class="alert alert-danger" role="alert">{{ erroApi }}</div>

    <div class="card border-0 shadow-sm">
      <div class="card-body p-4 p-lg-5">
        <form class="row g-3" @submit.prevent="salvarFornecedor">
          <div class="col-12">
            <h2 class="section-title mb-3">Dados do Fornecedor</h2>
          </div>

          <div class="col-md-6">
            <label for="nome" class="form-label fw-semibold">Nome</label>
            <input
              id="nome"
              v-model="fornecedor.nome"
              type="text"
              class="form-control"
              :class="{ 'is-invalid': erros.nome }"
              placeholder="Nome do fornecedor ou responsável"
              @blur="validarCampo('nome')"
            />
            <div v-if="erros.nome" class="text-danger mt-2 small">{{ erros.nome }}</div>
          </div>

          <div class="col-md-6">
            <label for="razaoSocial" class="form-label fw-semibold">Razão Social</label>
            <input
              id="razaoSocial"
              v-model="fornecedor.razaoSocial"
              type="text"
              class="form-control"
              :class="{ 'is-invalid': erros.razaoSocial }"
              placeholder="Nome empresarial"
              @blur="validarCampo('razaoSocial')"
            />
            <div v-if="erros.razaoSocial" class="text-danger mt-2 small">{{ erros.razaoSocial }}</div>
          </div>

          <div class="col-md-6">
            <label for="documento" class="form-label fw-semibold">CPF ou CNPJ</label>
            <input
              id="documento"
              v-model="fornecedor.documento"
              type="text"
              class="form-control"
              :class="{ 'is-invalid': erros.documento }"
              placeholder="Digite o CPF ou CNPJ"
              @blur="validarCampo('documento')"
            />
            <div v-if="erros.documento" class="text-danger mt-2 small">{{ erros.documento }}</div>
          </div>

          <div class="col-md-6">
            <label for="telefone" class="form-label fw-semibold">Telefone</label>
            <input
              id="telefone"
              v-model="fornecedor.telefone"
              type="tel"
              class="form-control"
              :class="{ 'is-invalid': erros.telefone }"
              placeholder="Digite o telefone"
              @blur="validarCampo('telefone')"
            />
            <div v-if="erros.telefone" class="text-danger mt-2 small">{{ erros.telefone }}</div>
          </div>

          <div class="col-md-6">
            <label for="tipoServico" class="form-label fw-semibold">Tipo de Serviço</label>
            <select
              id="tipoServico"
              v-model="fornecedor.tipoServico"
              class="form-select"
              :class="{ 'is-invalid': erros.tipoServico }"
              @blur="validarCampo('tipoServico')"
            >
              <option value="">Selecione</option>
              <option v-for="tipo in tiposServico" :key="tipo" :value="tipo">{{ tipo }}</option>
            </select>
            <div v-if="erros.tipoServico" class="text-danger mt-2 small">{{ erros.tipoServico }}</div>
          </div>

          <div class="col-12 d-flex justify-content-end gap-2 mt-4">
            <RouterLink class="btn btn-outline-secondary" :to="{ name: 'fornecedores' }">
              Cancelar
            </RouterLink>
            <button type="submit" class="btn btn-primary">
              {{ route.params.id ? 'Atualizar Fornecedor' : 'Cadastrar Fornecedor' }}
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<style scoped>
.page-shell { width: 100%; }
.page-header { display: flex; justify-content: space-between; align-items: flex-start; gap: 1rem; margin-bottom: 1.5rem; }
.page-header h1 { margin: 0; font-size: clamp(2.2rem, 3vw, 3rem); font-weight: 800; color: #1d2733; }
.page-header p { margin: 0.4rem 0 0; color: #5f6b7a; font-size: 1.1rem; }
.back-button { white-space: nowrap; }
.section-title { margin: 0; font-size: 2rem; font-weight: 700; color: #1f2937; }

@media (max-width: 768px) {
  .page-header { flex-direction: column; }
  .back-button { width: 100%; }
}
</style>
