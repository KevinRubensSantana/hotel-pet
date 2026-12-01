<script setup>
import { onMounted, ref } from 'vue';
import { RouterLink, useRoute } from 'vue-router';

const API_URL = 'http://localhost:3000';
const fornecedores = ref([]);
const mensagem = ref('');
const erro = ref('');
const route = useRoute();

async function carregarFornecedores() {
  erro.value = '';

  try {
    const resposta = await fetch(`${API_URL}/fornecedores`);

    if (!resposta.ok) {
      throw new Error();
    }

    fornecedores.value = await resposta.json();
  } catch {
    erro.value = 'Não foi possível carregar os fornecedores.';
  }
}

async function excluirFornecedor(id) {
  if (!window.confirm('Deseja realmente excluir este fornecedor?')) {
    return;
  }

  try {
    const resposta = await fetch(`${API_URL}/fornecedores/${id}`, {
      method: 'DELETE',
    });

    if (!resposta.ok) {
      throw new Error();
    }

    mensagem.value = 'Fornecedor excluído com sucesso!';
    await carregarFornecedores();
  } catch {
    erro.value = 'Não foi possível excluir o fornecedor.';
  }
}

onMounted(() => {
  if (route.query.sucesso) {
    mensagem.value = route.query.sucesso;
  }

  carregarFornecedores();
});
</script>

<template>
  <div class="page-shell">
    <header class="page-header">
      <div>
        <h1>Listagem de Fornecedores</h1>
        <p>Consulte os fornecedores cadastrados no PetSchool.</p>
      </div>

      <RouterLink class="btn btn-primary add-btn" :to="{ name: 'novo-fornecedor' }">
        <i class="bi bi-plus-circle me-2" aria-hidden="true"></i>
        Cadastrar Fornecedor
      </RouterLink>
    </header>

    <div v-if="mensagem" class="alert alert-success" role="alert">
      {{ mensagem }}
    </div>

    <div v-if="erro" class="alert alert-danger" role="alert">
      {{ erro }}
    </div>

    <div class="table-wrap">
      <table class="table table-hover align-middle">
        <thead>
          <tr>
            <th>Nome</th>
            <th>Razão Social</th>
            <th>CPF ou CNPJ</th>
            <th>Telefone</th>
            <th>Tipo de Serviço</th>
            <th>Ações</th>
          </tr>
        </thead>

        <tbody v-if="fornecedores.length">
          <tr v-for="fornecedor in fornecedores" :key="fornecedor.id">
            <td>{{ fornecedor.nome }}</td>
            <td>{{ fornecedor.razaoSocial }}</td>
            <td>{{ fornecedor.documento }}</td>
            <td>{{ fornecedor.telefone }}</td>
            <td>{{ fornecedor.tipoServico }}</td>
            <td>
              <div class="action-group">
                <RouterLink
                  class="btn btn-sm btn-outline-primary action-btn"
                  :to="`/fornecedores/${fornecedor.id}/editar`"
                >
                  Editar
                </RouterLink>
                <button
                  class="btn btn-sm btn-outline-danger action-btn danger-btn"
                  type="button"
                  @click="excluirFornecedor(fornecedor.id)"
                >
                  Excluir
                </button>
              </div>
            </td>
          </tr>
        </tbody>

        <tbody v-else>
          <tr>
            <td colspan="6" class="text-center text-body-secondary py-4">
              Nenhum fornecedor cadastrado.
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <div class="footer-text">Exibindo {{ fornecedores.length }} fornecedores</div>
  </div>
</template>

<style scoped>
.page-shell { width: 100%; }
.page-header { display: flex; align-items: flex-start; justify-content: space-between; gap: 1rem; margin-bottom: 1.5rem; }
.page-header h1 { margin: 0; font-size: clamp(2.2rem, 3vw, 3rem); font-weight: 800; color: #1d2733; }
.page-header p { margin: 0.4rem 0 0; color: #5f6b7a; font-size: 1.1rem; }
.add-btn { min-width: 220px; min-height: 48px; border-radius: 8px; font-weight: 700; font-size: 1.05rem; }
.table-wrap { width: 100%; overflow-x: auto; background: #fff; border: 1px solid #dde3ea; border-radius: 10px; }
.table { margin: 0; min-width: 900px; }
.table thead th { background: #edf0f3; color: #1e2a37; font-weight: 700; border-bottom: 1px solid #dde3ea; padding: 0.9rem 0.8rem; }
.table tbody td { padding: 0.9rem 0.8rem; vertical-align: middle; color: #1f2937; }
.action-group { display: flex; gap: 0.6rem; flex-wrap: wrap; }
.action-btn { min-width: 82px; border-radius: 7px; font-weight: 600; }
.footer-text { margin-top: 1rem; color: #5f6b7a; }

@media (max-width: 768px) {
  .page-header { flex-direction: column; align-items: stretch; }
  .add-btn { width: 100%; }
}
</style>
