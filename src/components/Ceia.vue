<template>
  <div class="ceia-view">
    <!-- HERO BANNER -->
    <div class="section-hero hero-ceia">
      <div class="ceia-hero-row">
        <div>
          <span class="hero-eyebrow">
            <AppIcon name="utensils" :size="13" />
            Mesa Compartilhada
          </span>
          <h1 class="hero-title">Cardápio da Ceia</h1>
          <p class="hero-subtitle">
            Escolha o que você vai preparar ou trazer para celebrarmos juntos na noite de Natal.
          </p>
        </div>

        <div class="ceia-hero-side">
          <div class="ceia-stats">
            <div class="ceia-stat">
              <span class="ceia-stat-num tabular-nums">{{ pratos.length }}</span>
              <span class="ceia-stat-lbl">pratos</span>
            </div>
            <div class="ceia-stat-divider"></div>
            <div class="ceia-stat">
              <span class="ceia-stat-num is-emerald tabular-nums">{{ totalGarantidos }}</span>
              <span class="ceia-stat-lbl">garantidos</span>
            </div>
          </div>

          <button @click="adicionarPrato" class="btn-gold">
            <AppIcon name="plus" :size="17" />
            <span>Adicionar prato</span>
          </button>
        </div>
      </div>
    </div>

    <!-- BARRA DE FILTROS -->
    <div class="filter-bar glass-card">
      <div class="filter-pills" role="tablist" aria-label="Filtrar por categoria">
        <button
          v-for="cat in categorias"
          :key="cat.value"
          type="button"
          class="filter-pill"
          :class="{ 'is-active': filtroCategoria === cat.value }"
          @click="filtroCategoria = cat.value"
        >
          <span>{{ cat.label }}</span>
          <span class="pill-badge tabular-nums">{{ contarCategoria(cat.value) }}</span>
        </button>
      </div>

      <div class="filter-person-wrap">
        <select v-model="filtroResponsavel" class="field-select filter-person-select" aria-label="Filtrar por pessoa">
          <option value="Todos">Todas as pessoas</option>
          <option value="Sem Ninguém">Livres (sem responsável)</option>
          <option v-for="nome in nomesFamilia" :key="nome" :value="nome">
            Levado por {{ nome }}
          </option>
        </select>
      </div>
    </div>

    <!-- GRADE DE PRATOS -->
    <div v-if="pratosFiltrados.length > 0" class="dishes-grid">
      <article v-for="prato in pratosFiltrados" :key="prato._id" class="dish-card glass-card">
        <div class="dish-card-top">
          <div class="dish-badges">
            <span class="cat-badge" :class="getCategoriaClass(prato.categoria)">
              {{ prato.categoria }}
            </span>
            <span v-if="calcularTotalPrato(prato) > 0" class="qty-badge tabular-nums">
              {{ calcularTotalPrato(prato) }}x total
            </span>
          </div>

          <div class="dish-controls">
            <button
              @click="editarPrato(prato)"
              class="btn-icon"
              title="Editar Prato"
              aria-label="Editar Prato"
            >
              <AppIcon name="edit" :size="15" />
            </button>
            <button
              @click="deletarPrato(prato._id)"
              class="btn-icon is-danger"
              title="Remover Prato"
              aria-label="Remover Prato"
            >
              <AppIcon name="trash" :size="15" />
            </button>
          </div>
        </div>

        <h3 class="dish-title">{{ prato.nomePrato }}</h3>

        <div class="dish-responsaveis">
          <template v-if="prato.responsaveis && prato.responsaveis.length > 0">
            <div
              v-for="resp in prato.responsaveis"
              :key="resp.nome"
              class="resp-row"
              :class="{ 'is-me': usuarioAtual === resp.nome }"
            >
              <div class="resp-info">
                <span class="resp-avatar">{{ getInitials(resp.nome) }}</span>
                <span class="resp-name">{{ resp.nome }}</span>
                <span class="resp-qty tabular-nums">{{ resp.quantidade }}x</span>
              </div>

              <button
                v-if="usuarioAtual === resp.nome"
                @click="desistirPrato(prato, resp.nome)"
                class="btn-giveup"
                title="Deixar de levar este prato"
              >
                Desistir
              </button>
            </div>
          </template>

          <div v-else class="resp-empty">
            <AppIcon name="clock" :size="15" />
            <span>Aguardando voluntário para levar</span>
          </div>
        </div>

        <div class="dish-footer">
          <button
            @click="assumirPrato(prato)"
            class="dish-claim-btn"
            :class="usuarioJaAssumiu(prato) ? 'btn-ghost' : 'btn-emerald'"
          >
            <AppIcon :name="usuarioJaAssumiu(prato) ? 'check-circle' : 'check'" :size="16" />
            <span>{{ usuarioJaAssumiu(prato) ? 'Você já vai levar' : 'Eu levo!' }}</span>
          </button>
        </div>
      </article>
    </div>

    <!-- ESTADO VAZIO -->
    <div v-else class="empty-card glass-panel">
      <div class="empty-icon">
        <AppIcon name="utensils" :size="28" />
      </div>
      <h3>Nenhum prato encontrado</h3>
      <p>
        {{
          pratos.length === 0
            ? 'O cardápio ainda está vazio. Adicione o primeiro prato da nossa ceia!'
            : 'Nenhum prato corresponde aos filtros selecionados.'
        }}
      </p>
      <div class="empty-actions">
        <button
          v-if="filtroCategoria !== 'Todas' || filtroResponsavel !== 'Todos'"
          @click="limparFiltros"
          class="btn-ghost"
        >
          Limpar filtros
        </button>
        <button @click="adicionarPrato" class="btn-gold">
          <AppIcon name="plus" :size="17" />
          <span>Adicionar item</span>
        </button>
      </div>
    </div>
  </div>

  <!-- BOTÃO FLUTUANTE (FAB) -->
  <teleport to="body">
    <div class="fab-container">
      <button @click="adicionarPrato" class="fab-btn is-gold" title="Adicionar item à ceia">
        <AppIcon name="plus" :size="18" />
        <span class="fab-label">Adicionar prato</span>
      </button>
    </div>
  </teleport>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue';
import Swal from 'sweetalert2';
import AppIcon from './AppIcon.vue';

const props = defineProps({
  participants: {
    type: Array,
    default: () => []
  },
  usuarioAtual: {
    type: String,
    default: ''
  }
});

const categorias = [
  { value: 'Todas', label: 'Todas' },
  { value: 'Principal', label: 'Principal' },
  { value: 'Acompanhamento', label: 'Acompanhamento' },
  { value: 'Sobremesa', label: 'Sobremesa' },
  { value: 'Bebida', label: 'Bebida' }
];

const pratos = ref([]);
const BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:3000';
const apiUrl = `${BASE_URL}/api/ceia`;

const getAuthHeaders = () => {
  const user = JSON.parse(localStorage.getItem('loggedInUser') || '{}');
  return { 'Content-Type': 'application/json', Authorization: `Bearer ${user.token}` };
};

const getInitials = (name) => {
  if (!name) return '?';
  const parts = name.trim().split(/\s+/);
  if (parts.length === 1) return parts[0].slice(0, 2).toUpperCase();
  return (parts[0][0] + parts[parts.length - 1][0]).toUpperCase();
};

const getCategoriaClass = (categoria) => {
  switch (categoria) {
    case 'Principal':
      return 'cat-principal';
    case 'Acompanhamento':
      return 'cat-acompanhamento';
    case 'Sobremesa':
      return 'cat-sobremesa';
    case 'Bebida':
      return 'cat-bebida';
    default:
      return 'cat-principal';
  }
};

const nomesFamilia = computed(() => props.participants.map((p) => p.name));

const filtroCategoria = ref('Todas');
const filtroResponsavel = ref('Todos');

const totalGarantidos = computed(() =>
  pratos.value.filter((p) => p.responsaveis && p.responsaveis.length > 0).length
);

const contarCategoria = (cat) => {
  if (cat === 'Todas') return pratos.value.length;
  return pratos.value.filter((p) => p.categoria === cat).length;
};

const limparFiltros = () => {
  filtroCategoria.value = 'Todas';
  filtroResponsavel.value = 'Todos';
};

const usuarioJaAssumiu = (prato) => {
  return Boolean(
    props.usuarioAtual &&
      prato.responsaveis &&
      prato.responsaveis.some((r) => r.nome === props.usuarioAtual)
  );
};

const pratosFiltrados = computed(() => {
  return pratos.value.filter((prato) => {
    if (filtroCategoria.value !== 'Todas' && prato.categoria !== filtroCategoria.value) {
      return false;
    }
    if (filtroResponsavel.value === 'Sem Ninguém') {
      if (prato.responsaveis && prato.responsaveis.length > 0) return false;
    } else if (filtroResponsavel.value !== 'Todos') {
      if (!prato.responsaveis || !prato.responsaveis.some((r) => r.nome === filtroResponsavel.value)) {
        return false;
      }
    }
    return true;
  });
});

const calcularTotalPrato = (prato) => {
  if (!prato.responsaveis) return 0;
  return prato.responsaveis.reduce((soma, pessoa) => soma + (pessoa.quantidade || 1), 0);
};

const fetchPratos = async () => {
  try {
    const res = await fetch(apiUrl);
    pratos.value = await res.json();
  } catch (error) {
    console.error('Erro:', error);
  }
};
onMounted(() => fetchPratos());

// FORMULÁRIO PARA ASSUMIR UM PRATO
const assumirPrato = async (prato) => {
  if (!props.usuarioAtual) {
    Swal.fire(
      'Identifique-se!',
      'Por favor, selecione quem é você no canto superior direito da página antes de assumir um prato.',
      'warning'
    );
    return;
  }

  if (prato.responsaveis && prato.responsaveis.some((r) => r.nome === props.usuarioAtual)) {
    Swal.fire(
      'Já garantido!',
      'Você já assumiu este prato. Se quiser mudar a quantidade, clique em Desistir e assuma novamente.',
      'info'
    );
    return;
  }

  const { value: formValues } = await Swal.fire({
    title: 'Confirmar Prato',
    html: `
      <p style="margin: 0 0 16px; color: #dfd0c5;">
        <strong style="color: #faecc4;">${props.usuarioAtual}</strong> vai levar:
        <strong style="color: #ffffff;">${prato.nomePrato}</strong>
      </p>
      <div class="swal-form-group" style="margin-bottom: 0;">
        <label class="swal-form-label" for="swal-qtd">Quantidade (ex: 2 refrigerantes, 1 travessa)</label>
        <input id="swal-qtd" type="number" min="1" class="swal2-input" value="1">
      </div>
    `,
    icon: 'question',
    showCancelButton: true,
    confirmButtonText: 'Sim, eu levo!',
    cancelButtonText: 'Cancelar',
    preConfirm: () => {
      const qtd = document.getElementById('swal-qtd').value;
      if (!qtd || qtd < 1) {
        Swal.showValidationMessage('A quantidade deve ser pelo menos 1!');
      }
      return qtd;
    }
  });

  if (formValues) {
    try {
      const novosResponsaveis = prato.responsaveis ? [...prato.responsaveis] : [];
      novosResponsaveis.push({ nome: props.usuarioAtual, quantidade: parseInt(formValues) });

      await fetch(`${apiUrl}/${prato._id}/assumir`, {
        method: 'PUT',
        headers: getAuthHeaders(),
        body: JSON.stringify({ responsaveis: novosResponsaveis })
      });
      Swal.fire('Combinado!', `${prato.nomePrato} está garantido por ${props.usuarioAtual}!`, 'success');
      fetchPratos();
    } catch (error) {
      Swal.fire('Erro', 'Não foi possível salvar.', 'error');
    }
  }
};

// ADICIONAR PRATO
const adicionarPrato = async () => {
  const { value: formValues } = await Swal.fire({
    title: 'Adicionar à Ceia',
    html: `
      <div class="swal-form-group">
        <label class="swal-form-label" for="swal-input1">O que vai ser servido?</label>
        <input id="swal-input1" class="swal2-input" placeholder="Ex: Salpicão, Rabanada, Espumante...">
      </div>
      <div class="swal-form-group" style="margin-bottom: 0;">
        <label class="swal-form-label" for="swal-input2">Categoria</label>
        <select id="swal-input2" class="swal2-select">
          <option value="Principal">Prato Principal</option>
          <option value="Acompanhamento">Acompanhamento</option>
          <option value="Sobremesa">Sobremesa</option>
          <option value="Bebida">Bebida</option>
        </select>
      </div>
    `,
    focusConfirm: false,
    showCancelButton: true,
    confirmButtonText: 'Adicionar ao cardápio',
    cancelButtonText: 'Cancelar',
    preConfirm: () => {
      const prato = document.getElementById('swal-input1').value;
      const categoria = document.getElementById('swal-input2').value;
      if (!prato) Swal.showValidationMessage('Você precisa digitar o nome do prato!');
      return [prato, categoria];
    }
  });

  if (formValues) {
    try {
      await fetch(apiUrl, {
        method: 'POST',
        headers: getAuthHeaders(),
        body: JSON.stringify({ nomePrato: formValues[0], categoria: formValues[1] })
      });
      Swal.fire('Adicionado!', 'O item entrou para o cardápio.', 'success');
      fetchPratos();
    } catch (error) {
      Swal.fire('Erro', 'Falha ao adicionar item.', 'error');
    }
  }
};

const editarPrato = async (prato) => {
  const safeName = String(prato.nomePrato || '').replace(/"/g, '&quot;');
  const { value: formValues } = await Swal.fire({
    title: 'Editar Prato',
    html: `
      <div class="swal-form-group">
        <label class="swal-form-label" for="swal-edit1">Nome do Prato</label>
        <input id="swal-edit1" class="swal2-input" value="${safeName}">
      </div>
      <div class="swal-form-group" style="margin-bottom: 0;">
        <label class="swal-form-label" for="swal-edit2">Categoria</label>
        <select id="swal-edit2" class="swal2-select">
          <option value="Principal" ${prato.categoria === 'Principal' ? 'selected' : ''}>Prato Principal</option>
          <option value="Acompanhamento" ${prato.categoria === 'Acompanhamento' ? 'selected' : ''}>Acompanhamento</option>
          <option value="Sobremesa" ${prato.categoria === 'Sobremesa' ? 'selected' : ''}>Sobremesa</option>
          <option value="Bebida" ${prato.categoria === 'Bebida' ? 'selected' : ''}>Bebida</option>
        </select>
      </div>
    `,
    focusConfirm: false,
    showCancelButton: true,
    confirmButtonText: 'Salvar alterações',
    cancelButtonText: 'Cancelar',
    preConfirm: () => {
      const nome = document.getElementById('swal-edit1').value;
      const cat = document.getElementById('swal-edit2').value;
      if (!nome) Swal.showValidationMessage('Digite o nome do prato!');
      return { nomePrato: nome, categoria: cat };
    }
  });

  if (formValues) {
    try {
      await fetch(`${apiUrl}/${prato._id}`, {
        method: 'PUT',
        headers: getAuthHeaders(),
        body: JSON.stringify(formValues)
      });
      Swal.fire('Atualizado!', 'Prato modificado com sucesso.', 'success');
      fetchPratos();
    } catch (e) {
      Swal.fire('Erro', 'Não foi possível editar.', 'error');
    }
  }
};

const deletarPrato = async (id) => {
  const confirm = await Swal.fire({
    title: 'Apagar prato?',
    text: 'Remover este item do cardápio?',
    icon: 'warning',
    showCancelButton: true,
    confirmButtonText: 'Sim, apagar',
    cancelButtonText: 'Cancelar'
  });
  if (confirm.isConfirmed) {
    try {
      await fetch(`${apiUrl}/${id}`, { method: 'DELETE', headers: getAuthHeaders() });
      fetchPratos();
    } catch (error) {
      Swal.fire('Erro', 'Não foi possível apagar.', 'error');
    }
  }
};

const desistirPrato = async (prato, nomeDesistente) => {
  const confirm = await Swal.fire({
    title: 'Desistir do prato?',
    text: `Deixar de levar "${prato.nomePrato}"?`,
    icon: 'warning',
    showCancelButton: true,
    confirmButtonText: 'Sim, desistir',
    cancelButtonText: 'Cancelar'
  });
  if (confirm.isConfirmed) {
    try {
      const novosResponsaveis = prato.responsaveis.filter((r) => r.nome !== nomeDesistente);

      await fetch(`${apiUrl}/${prato._id}/assumir`, {
        method: 'PUT',
        headers: getAuthHeaders(),
        body: JSON.stringify({ responsaveis: novosResponsaveis })
      });
      Swal.fire('Pronto', `Você desistiu de ${prato.nomePrato}.`, 'success');
      fetchPratos();
    } catch (e) {
      Swal.fire('Erro', 'Não foi possível atualizar.', 'error');
    }
  }
};
</script>

<style scoped>
.hero-ceia {
  background-image: url('/img/ceia.jpg');
}

.ceia-hero-row {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 20px;
  flex-wrap: wrap;
}

.ceia-hero-side {
  display: flex;
  align-items: center;
  gap: 14px;
  flex-wrap: wrap;
}

.ceia-stats {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 10px 18px;
  border-radius: var(--radius-md);
  background: rgba(18, 6, 10, 0.72);
  border: 1px solid var(--border-subtle);
  backdrop-filter: blur(12px);
}

.ceia-stat {
  display: flex;
  flex-direction: column;
  align-items: center;
  line-height: 1.1;
}

.ceia-stat-num {
  font-family: var(--font-display);
  font-size: 1.35rem;
  font-weight: 700;
  color: var(--gold-200);
}

.ceia-stat-num.is-emerald {
  color: #7ee3b8;
}

.ceia-stat-lbl {
  font-size: 0.72rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--text-muted);
  margin-top: 3px;
}

.ceia-stat-divider {
  width: 1px;
  height: 28px;
  background: var(--border-subtle);
}

/* Filter Bar */
.filter-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  flex-wrap: wrap;
  padding: 14px 16px;
  margin-bottom: 22px;
}

.pill-badge {
  font-size: 0.72rem;
  font-weight: 700;
  padding: 1px 6px;
  border-radius: 999px;
  background: rgba(0, 0, 0, 0.22);
}

.filter-pill.is-active .pill-badge {
  background: rgba(34, 8, 13, 0.16);
  color: #22080d;
}

.filter-person-wrap {
  min-width: 220px;
  flex: 0 1 250px;
}

.filter-person-select {
  padding: 10px 38px 10px 14px;
  font-size: 0.88rem;
}

/* Dishes Grid */
.dishes-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(295px, 1fr));
  gap: 18px;
}

.dish-card {
  display: flex;
  flex-direction: column;
  padding: 20px;
}

.dish-card:hover {
  transform: translateY(-2px);
}

.dish-card-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  margin-bottom: 12px;
}

.dish-badges {
  display: flex;
  align-items: center;
  gap: 7px;
  flex-wrap: wrap;
}

.cat-badge {
  display: inline-flex;
  align-items: center;
  padding: 4px 10px;
  border-radius: var(--radius-pill);
  font-size: 0.72rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.cat-principal {
  background: rgba(240, 191, 92, 0.16);
  border: 1px solid rgba(240, 191, 92, 0.34);
  color: #fae0a5;
}

.cat-acompanhamento {
  background: var(--emerald-soft);
  border: 1px solid var(--emerald-border);
  color: #84e6bc;
}

.cat-sobremesa {
  background: rgba(240, 118, 146, 0.16);
  border: 1px solid rgba(240, 118, 146, 0.35);
  color: #ffb4c6;
}

.cat-bebida {
  background: rgba(112, 188, 245, 0.16);
  border: 1px solid rgba(112, 188, 245, 0.35);
  color: #b4dfff;
}

.qty-badge {
  font-size: 0.75rem;
  font-weight: 700;
  padding: 4px 9px;
  border-radius: var(--radius-pill);
  background: rgba(255, 245, 232, 0.08);
  color: var(--text-secondary);
}

.dish-controls {
  display: flex;
  gap: 6px;
}

.dish-title {
  margin: 0 0 16px;
  font-family: var(--font-display);
  font-size: 1.32rem;
  font-weight: 700;
  color: var(--text-primary);
  line-height: 1.25;
}

.dish-responsaveis {
  display: flex;
  flex-direction: column;
  gap: 8px;
  flex: 1;
  margin-bottom: 18px;
  padding-top: 14px;
  border-top: 1px solid var(--border-subtle);
}

.resp-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 8px 11px;
  border-radius: var(--radius-sm);
  background: rgba(255, 245, 232, 0.045);
  border: 1px solid rgba(246, 224, 174, 0.1);
}

.resp-row.is-me {
  background: var(--emerald-soft);
  border-color: var(--emerald-border);
}

.resp-info {
  display: flex;
  align-items: center;
  gap: 8px;
  min-width: 0;
}

.resp-avatar {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 0.68rem;
  font-weight: 700;
  background: var(--grad-gold);
  color: #23090e;
  flex-shrink: 0;
}

.resp-name {
  font-size: 0.88rem;
  font-weight: 600;
  color: var(--text-primary);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.resp-qty {
  font-size: 0.78rem;
  font-weight: 700;
  padding: 2px 7px;
  border-radius: var(--radius-pill);
  background: rgba(0, 0, 0, 0.28);
  color: var(--gold-200);
}

.btn-giveup {
  background: transparent;
  border: 1px solid var(--ruby-border);
  color: #ff9ba3;
  padding: 4px 10px;
  border-radius: 8px;
  font-size: 0.76rem;
  font-weight: 600;
  cursor: pointer;
  white-space: nowrap;
  transition: all var(--transition-fast);
}

.btn-giveup:hover {
  background: var(--ruby-soft);
  color: #ffffff;
}

.resp-empty {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 12px;
  border-radius: var(--radius-sm);
  border: 1px dashed var(--border-subtle);
  color: var(--text-muted);
  font-size: 0.84rem;
}

.dish-footer {
  margin-top: auto;
}

.dish-claim-btn {
  width: 100%;
}

/* Empty State */
.empty-card {
  padding: 48px 24px;
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.empty-icon {
  width: 60px;
  height: 60px;
  border-radius: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--surface-subtle);
  border: 1px solid var(--border-subtle);
  color: var(--gold-300);
  margin-bottom: 16px;
}

.empty-card h3 {
  margin: 0 0 8px;
  font-size: 1.35rem;
}

.empty-card p {
  margin: 0 0 22px;
  color: var(--text-secondary);
  max-width: 380px;
}

.empty-actions {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  justify-content: center;
}

@media (max-width: 640px) {
  .filter-person-wrap {
    width: 100%;
    flex: 1 1 100%;
  }

  .dishes-grid {
    grid-template-columns: 1fr;
  }

  .fab-btn {
    padding: 11px 16px;
    font-size: 0.84rem;
  }
}
</style>
