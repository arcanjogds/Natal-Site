<template>
  <div class="presentes-view">
    <!-- HERO BANNER -->
    <div class="section-hero hero-presentes">
      <div class="presentes-hero-row">
        <div>
          <span class="hero-eyebrow">
            <AppIcon name="shopping-bag" :size="13" />
            Lista de Desejos
          </span>
          <h1 class="hero-title">Vitrine de Presentes</h1>
          <p class="hero-subtitle">
            Veja dicas do que a família gostaria de ganhar e cadastre seus pedidos individuais ou kits combinados.
          </p>
        </div>

        <div class="presentes-hero-actions">
          <button @click="adicionarPresente(false)" class="btn-ghost hero-secondary-btn">
            <AppIcon name="gift" :size="16" />
            <span>Pedido Individual</span>
          </button>
          <button @click="adicionarPresente(true)" class="btn-gold">
            <AppIcon name="package" :size="17" />
            <span>Criar um Kit</span>
          </button>
        </div>
      </div>
    </div>

    <!-- BARRA DE FILTRO POR FAMILIAR -->
    <div class="filter-bar glass-card">
      <div class="family-chips" role="tablist" aria-label="Filtrar por familiar">
        <button
          type="button"
          class="filter-pill"
          :class="{ 'is-active': filtroFamiliar === '' }"
          @click="filtroFamiliar = ''"
        >
          <AppIcon name="users" :size="14" />
          <span>Todos</span>
        </button>

        <button
          v-for="nome in nomesFamilia"
          :key="nome"
          type="button"
          class="filter-pill"
          :class="{ 'is-active': filtroFamiliar === nome }"
          @click="filtroFamiliar = nome"
        >
          <span>{{ nome }}</span>
          <span v-if="getPresentes(nome).length > 0" class="chip-count tabular-nums">
            {{ getPresentes(nome).length }}
          </span>
        </button>
      </div>

      <div class="filter-select-wrap">
        <select v-model="filtroFamiliar" class="field-select filter-select" aria-label="Selecionar familiar">
          <option value="">Ver lista de todos</option>
          <option v-for="nome in nomesFamilia" :key="nome" :value="nome">
            Apenas de {{ nome }}
          </option>
        </select>
      </div>
    </div>

    <!-- LISTA DE CARDS POR PESSOA -->
    <div class="people-stack">
      <section v-for="nome in nomesFiltrados" :key="nome" class="person-card glass-panel">
        <!-- HEADER DA PESSOA -->
        <header class="person-header">
          <div class="person-identity">
            <span class="avatar-badge">{{ getInitials(nome) }}</span>
            <div>
              <div class="person-name-row">
                <h2 class="person-name">{{ nome }}</h2>
                <span v-if="usuarioAtual === nome" class="me-badge">Sua lista</span>
              </div>
              <p class="person-meta">
                {{
                  getPresentes(nome).length === 0
                    ? 'Nenhuma sugestão cadastrada ainda'
                    : getPresentes(nome).length === 1
                      ? '1 sugestão de presente'
                      : `${getPresentes(nome).length} sugestões de presentes`
                }}
              </p>
            </div>
          </div>

          <div v-if="usuarioAtual === nome" class="person-owner-actions">
            <button @click="adicionarPresente(false)" class="btn-ghost btn-compact">
              <AppIcon name="plus" :size="14" />
              <span>Individual</span>
            </button>
            <button @click="adicionarPresente(true)" class="btn-emerald btn-compact">
              <AppIcon name="package" :size="14" />
              <span>Novo Kit</span>
            </button>
          </div>
        </header>

        <!-- PRESENTES DA PESSOA -->
        <div class="person-body">
          <div v-if="getPresentes(nome).length === 0" class="person-empty">
            <AppIcon name="gift" :size="20" />
            <span>
              {{
                usuarioAtual === nome
                  ? 'Você ainda não adicionou desejos. Crie um pedido individual ou monte um kit!'
                  : `${nome} ainda não cadastrou sugestões de presente.`
              }}
            </span>
          </div>

          <div v-else class="wishes-grid">
            <article
              v-for="kit in getPresentes(nome)"
              :key="kit._id"
              class="wish-card"
              :class="kit.isKit !== false ? 'is-kit' : 'is-individual'"
            >
              <!-- TOPO DO CARD (TAG + AÇÕES DO DONO) -->
              <div class="wish-top">
                <span class="wish-type-badge" :class="kit.isKit !== false ? 'is-gold' : 'is-subtle'">
                  <AppIcon :name="kit.isKit !== false ? 'package' : 'gift'" :size="12" />
                  <span>{{ kit.isKit !== false ? 'Kit de Presentes' : 'Pedido Individual' }}</span>
                </span>

                <div v-if="usuarioAtual === nome" class="wish-owner-controls">
                  <button
                    v-if="kit.isKit !== false"
                    @click="editarKit(kit)"
                    class="btn-icon"
                    title="Editar nome do kit"
                    aria-label="Editar nome do kit"
                  >
                    <AppIcon name="edit" :size="14" />
                  </button>
                  <button
                    v-if="kit.isKit === false"
                    @click="editarIndividual(kit)"
                    class="btn-icon"
                    title="Editar item"
                    aria-label="Editar item"
                  >
                    <AppIcon name="edit" :size="14" />
                  </button>
                  <button
                    @click="deletarPresente(kit._id)"
                    class="btn-icon is-danger"
                    title="Remover pedido completo"
                    aria-label="Remover pedido completo"
                  >
                    <AppIcon name="trash" :size="14" />
                  </button>
                </div>
              </div>

              <!-- CABEÇALHO DO KIT -->
              <template v-if="kit.isKit !== false">
                <h3 class="kit-title">{{ kit.nomeKit }}</h3>
                <div class="kit-total-bar">
                  <span class="kit-total-label">Valor total do kit</span>
                  <span class="kit-total-value tabular-nums">
                    R$ {{ formatarValor(calcularSomaKit(kit)) }}
                  </span>
                </div>
              </template>

              <!-- ITENS -->
              <div class="wish-items">
                <div
                  v-for="(item, idx) in kit.itens"
                  :key="idx"
                  :class="kit.isKit !== false ? 'sub-item-card' : 'single-item-body'"
                >
                  <button
                    v-if="usuarioAtual === nome && kit.isKit !== false"
                    @click="deletarSubItem(kit, idx)"
                    class="sub-item-remove"
                    title="Remover item do kit"
                    aria-label="Remover item do kit"
                  >
                    <AppIcon name="x" :size="13" />
                  </button>

                  <div class="item-head">
                    <h4 class="item-name">{{ item.item }}</h4>
                    <span v-if="item.valor" class="price-pill tabular-nums">
                      R$ {{ formatarValor(item.valor) }}
                    </span>
                  </div>

                  <p v-if="item.tamanhoEspecificacao" class="item-desc">
                    {{ item.tamanhoEspecificacao }}
                  </p>

                  <div v-if="parseLinks(item.linkLoja).length > 0" class="store-links">
                    <a
                      v-for="(link, i) in parseLinks(item.linkLoja)"
                      :key="i"
                      :href="link"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="store-link-pill"
                    >
                      <span>Ver na loja {{ parseLinks(item.linkLoja).length > 1 ? i + 1 : '' }}</span>
                      <AppIcon name="external-link" :size="13" />
                    </a>
                  </div>
                </div>
              </div>

              <!-- BOTÃO ADICIONAR SUB-ITEM AO KIT -->
              <button
                v-if="usuarioAtual === nome && kit.isKit !== false"
                @click="adicionarSubItem(kit)"
                class="add-subitem-btn"
              >
                <AppIcon name="plus" :size="15" />
                <span>Adicionar item ao kit</span>
              </button>
            </article>
          </div>
        </div>
      </section>
    </div>
  </div>

  <!-- BOTÕES FLUTUANTES (FAB) -->
  <teleport to="body">
    <div class="fab-container">
      <button @click="adicionarPresente(false)" class="fab-btn is-surface" title="Adicionar pedido individual">
        <AppIcon name="gift" :size="17" />
        <span class="fab-label">Pedido Individual</span>
      </button>
      <button @click="adicionarPresente(true)" class="fab-btn is-gold" title="Criar um Kit de presentes">
        <AppIcon name="package" :size="17" />
        <span class="fab-label">Criar um Kit</span>
      </button>
    </div>
  </teleport>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue';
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
  },
  filtroInicial: {
    type: String,
    default: ''
  }
});

const presentes = ref([]);
const BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:3000';
const apiUrl = `${BASE_URL}/api/presentes`;

const getAuthHeaders = () => {
  const user = JSON.parse(localStorage.getItem('loggedInUser') || '{}');
  return { 'Content-Type': 'application/json', Authorization: `Bearer ${user.token || ''}` };
};

const getInitials = (name) => {
  if (!name) return '?';
  const parts = name.trim().split(/\s+/);
  if (parts.length === 1) return parts[0].slice(0, 2).toUpperCase();
  return (parts[0][0] + parts[parts.length - 1][0]).toUpperCase();
};

const formatarValor = (valor) => {
  return Number(valor || 0).toFixed(2).replace('.', ',');
};

const parseLinks = (linkLoja) => {
  if (!linkLoja) return [];
  return String(linkLoja)
    .split(/\\n|\r?\n/)
    .map((l) => l.trim())
    .filter(Boolean);
};

const nomesFamilia = computed(() => props.participants.map((p) => p.name));

const filtroFamiliar = ref(props.filtroInicial);

watch(
  () => props.filtroInicial,
  (novoFiltro) => {
    if (novoFiltro !== undefined) {
      filtroFamiliar.value = novoFiltro;
    }
  }
);

const nomesFiltrados = computed(() => {
  if (filtroFamiliar.value) return [filtroFamiliar.value];
  return nomesFamilia.value;
});

const calcularSomaKit = (kit) => {
  if (!kit || !kit.itens) return 0;
  return kit.itens.reduce((acc, curr) => acc + (curr.valor || 0), 0);
};

const getPresentes = (nome) => {
  const pedidos = presentes.value.filter((p) => p.nomeFamiliar === nome);
  return pedidos.sort((a, b) => calcularSomaKit(a) - calcularSomaKit(b));
};

const fetchPresentes = async () => {
  try {
    const res = await fetch(apiUrl);
    presentes.value = await res.json();
  } catch (error) {
    console.error(error);
  }
};
onMounted(() => fetchPresentes());

// Expor globalmente para o Swal poder acessar no oninput
window.formatarMoeda = function (input) {
  let valor = input.value.replace(/\D/g, '');
  if (!valor) {
    input.value = '';
    return;
  }
  valor = (parseInt(valor, 10) / 100).toFixed(2) + '';
  valor = valor.replace('.', ',');
  valor = valor.replace(/(\d)(?=(\d{3})+(?!\d))/g, '$1.');
  input.value = 'R$ ' + valor;
};

const renderLinksInput = (containerId, initialLinks) => {
  const container = document.getElementById(containerId);
  if (!container) return;

  let linksArray = initialLinks ? parseLinks(initialLinks) : [''];
  if (linksArray.length === 0) linksArray = [''];

  const render = (arr) => {
    container.innerHTML = '';
    arr.forEach((link, index) => {
      const div = document.createElement('div');
      div.style.display = 'flex';
      div.style.alignItems = 'center';
      div.style.gap = '8px';
      div.style.marginBottom = '8px';

      const input = document.createElement('input');
      input.className = 'swal2-input swal-link-input';
      input.style.margin = '0';
      input.style.flex = '1';
      input.style.fontSize = '14px';
      input.placeholder = `https://... (Link ${index + 1})`;
      input.value = link;

      div.appendChild(input);

      if (index === arr.length - 1) {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.innerHTML = '+';
        btn.title = 'Adicionar outro link';
        btn.style.background = 'linear-gradient(135deg, #3eb584, #1b6d4c)';
        btn.style.color = '#ffffff';
        btn.style.border = '1px solid rgba(255,255,255,0.18)';
        btn.style.borderRadius = '12px';
        btn.style.width = '42px';
        btn.style.height = '42px';
        btn.style.fontSize = '22px';
        btn.style.lineHeight = '1';
        btn.style.cursor = 'pointer';
        btn.style.display = 'flex';
        btn.style.alignItems = 'center';
        btn.style.justifyContent = 'center';
        btn.style.flexShrink = '0';
        btn.onclick = () => {
          const currentInputs = Array.from(container.querySelectorAll('.swal-link-input')).map(
            (inp) => inp.value
          );
          currentInputs.push('');
          render(currentInputs);
        };
        div.appendChild(btn);
      } else {
        const spacer = document.createElement('div');
        spacer.style.width = '42px';
        spacer.style.flexShrink = '0';
        div.appendChild(spacer);
      }

      container.appendChild(div);
    });
  };
  render(linksArray);
};

const getLinksValues = (containerId) => {
  const container = document.getElementById(containerId);
  if (!container) return '';
  const inputs = Array.from(container.querySelectorAll('.swal-link-input'));
  return inputs
    .map((inp) => inp.value.trim())
    .filter((l) => l)
    .map((l) => (l.startsWith('http') ? l : 'https://' + l))
    .join('\\n');
};

const escapeAttr = (val) => String(val || '').replace(/"/g, '&quot;');

const adicionarPresente = async (isKit = false) => {
  if (!props.usuarioAtual) {
    Swal.fire(
      'Identifique-se!',
      'Por favor, selecione quem é você no canto superior direito da página antes de criar um pedido.',
      'warning'
    );
    return;
  }

  let itensDoPedido = [];
  let nomeKitCache = '';
  let finalResult = null;

  while (true) {
    let itensHtml = '';
    if (itensDoPedido.length > 0) {
      itensHtml = '<div class="swal-summary-box">';
      itensHtml += '<strong>Itens já adicionados ao kit:</strong><ul>';
      itensDoPedido.forEach((it) => {
        itensHtml += `<li>${it.item} — R$ ${formatarValor(it.valor)}</li>`;
      });
      itensHtml += '</ul></div>';
    }

    const titulo = isKit ? 'Criar Kit de Presentes' : 'Novo Pedido Individual';
    let htmlForm = '<div style="text-align: left;">';

    if (isKit && itensDoPedido.length === 0) {
      htmlForm += `
        <div class="swal-form-group">
          <label class="swal-form-label" for="swal-nome-kit">Nome do Kit (Ex: Kit Praia, Kit Café)</label>
          <input id="swal-nome-kit" class="swal2-input" placeholder="Opcional" value="${escapeAttr(nomeKitCache)}">
        </div>
        <hr style="border: none; border-top: 1px solid rgba(246, 224, 174, 0.16); margin: 16px 0;">
      `;
    } else if (isKit) {
      htmlForm += `<input type="hidden" id="swal-nome-kit" value="${escapeAttr(nomeKitCache)}">`;
    }

    htmlForm += itensHtml;

    if (isKit && itensDoPedido.length > 0) {
      htmlForm += `<p style="margin: 0 0 12px; font-weight: 700; color: #faecc4; font-size: 0.92rem;">Adicionar mais um item ao kit</p>`;
    }

    htmlForm += `
      <div class="swal-form-group">
        <label class="swal-form-label" for="swal-item">Item</label>
        <input id="swal-item" class="swal2-input" placeholder="Ex: Perfume, Camiseta, Livro...">
      </div>

      <div class="swal-form-group">
        <label class="swal-form-label" for="swal-valor">Valor aproximado (R$)</label>
        <input id="swal-valor" type="text" oninput="window.formatarMoeda(this)" class="swal2-input" placeholder="R$ 0,00">
      </div>

      <div class="swal-form-group">
        <label class="swal-form-label" for="swal-espec">Tamanho, cor ou observação</label>
        <input id="swal-espec" class="swal2-input" placeholder="Ex: Tamanho M, cor azul marinho">
      </div>

      <div class="swal-form-group" style="margin-bottom: 14px;">
        <label class="swal-form-label">Links da loja (opcional)</label>
        <div id="swal-links-container"></div>
      </div>
    `;

    if (isKit) {
      htmlForm += `
        <button id="btn-add-mais" type="button" class="swal-dashed-btn">+ Adicionar mais um item a este kit</button>
      `;
    }

    htmlForm += '</div>';

    const res = await Swal.fire({
      title: titulo,
      html: htmlForm,
      showCancelButton: true,
      confirmButtonText: 'Salvar Pedido',
      cancelButtonText: 'Cancelar',
      didOpen: () => {
        renderLinksInput('swal-links-container', '');
        if (isKit) {
          const btnAdd = document.getElementById('btn-add-mais');
          if (btnAdd) {
            btnAdd.addEventListener('click', () => {
              window._addMaisClicked = true;
              Swal.clickConfirm();
            });
          }
        }
      },
      preConfirm: () => {
        const isAddMais = window._addMaisClicked;
        window._addMaisClicked = false;

        const item = document.getElementById('swal-item').value;
        const nomeKitEl = document.getElementById('swal-nome-kit');
        let nomeKit = nomeKitEl ? nomeKitEl.value : '';
        if (!nomeKit) {
          nomeKit =
            nomeKitCache ||
            (itensDoPedido.length > 0 ? itensDoPedido[0].item : item || 'Pedido de Presente');
        }
        const valorInput = document.getElementById('swal-valor').value;
        const valor =
          parseFloat(valorInput.replace('R$ ', '').replace(/\./g, '').replace(',', '.')) || 0;
        const tamanhoEspecificacao = document.getElementById('swal-espec').value;
        const linkLoja = getLinksValues('swal-links-container');

        if (isKit && isAddMais) {
          if (!item) {
            Swal.showValidationMessage('Preencha o nome do item antes de adicionar!');
            return false;
          }
          itensDoPedido.push({ item, valor, tamanhoEspecificacao, linkLoja });
          return { addMais: true, nomeKitAtual: nomeKit };
        } else {
          const finalItens = [...itensDoPedido];
          if (item) {
            finalItens.push({ item, valor, tamanhoEspecificacao, linkLoja });
          }
          if (finalItens.length === 0) {
            Swal.showValidationMessage('Adicione pelo menos 1 item para criar o pedido!');
            return false;
          }
          return { addMais: false, nomeKit, finalItens };
        }
      }
    });

    if (res.isDismissed) return;
    if (res.isConfirmed) {
      if (res.value.addMais) {
        nomeKitCache = res.value.nomeKitAtual;
        continue;
      } else {
        finalResult = res.value;
        break;
      }
    }
  }

  if (finalResult) {
    try {
      const payload = {
        nomeFamiliar: props.usuarioAtual,
        nomeKit: finalResult.nomeKit,
        isKit: isKit,
        itens: finalResult.finalItens
      };
      await fetch(apiUrl, {
        method: 'POST',
        headers: getAuthHeaders(),
        body: JSON.stringify(payload)
      });
      Swal.fire('Pronto!', 'Seu pedido foi adicionado à vitrine!', 'success');
      fetchPresentes();
    } catch (error) {
      Swal.fire('Erro', 'Falha ao conectar.', 'error');
    }
  }
};

const editarKit = async (kit) => {
  const { value: formValues } = await Swal.fire({
    title: 'Editar Nome do Kit',
    html: `
      <div class="swal-form-group" style="margin-bottom: 0;">
        <label class="swal-form-label" for="swal-edit-nome">Nome do Pedido (Ex: Kit Verão)</label>
        <input id="swal-edit-nome" class="swal2-input" value="${escapeAttr(kit.nomeKit)}">
      </div>
    `,
    showCancelButton: true,
    confirmButtonText: 'Salvar',
    cancelButtonText: 'Cancelar',
    preConfirm: () => {
      const nomeKit = document.getElementById('swal-edit-nome').value || 'Pedido de Presente';
      return { nomeKit };
    }
  });

  if (formValues) {
    try {
      await fetch(`${apiUrl}/${kit._id}`, {
        method: 'PUT',
        headers: getAuthHeaders(),
        body: JSON.stringify(formValues)
      });
      Swal.fire('Atualizado!', 'Pedido modificado.', 'success');
      fetchPresentes();
    } catch (e) {
      Swal.fire('Erro', 'Falha ao conectar.', 'error');
    }
  }
};

const editarIndividual = async (kit) => {
  const item = kit.itens && kit.itens.length > 0 ? kit.itens[0] : {};
  const { value: formValues } = await Swal.fire({
    title: 'Editar Pedido Individual',
    html: `
      <div class="swal-form-group">
        <label class="swal-form-label" for="swal-edit-ind-item">Item</label>
        <input id="swal-edit-ind-item" class="swal2-input" value="${escapeAttr(item.item)}">
      </div>
      <div class="swal-form-group">
        <label class="swal-form-label" for="swal-edit-ind-valor">Valor aproximado (R$)</label>
        <input id="swal-edit-ind-valor" type="text" oninput="window.formatarMoeda(this)" class="swal2-input" value="R$ ${formatarValor(item.valor)}">
      </div>
      <div class="swal-form-group">
        <label class="swal-form-label" for="swal-edit-ind-desc">Descrição / Tamanho</label>
        <input id="swal-edit-ind-desc" class="swal2-input" value="${escapeAttr(item.tamanhoEspecificacao)}">
      </div>
      <div class="swal-form-group" style="margin-bottom: 0;">
        <label class="swal-form-label">Links da loja</label>
        <div id="swal-edit-ind-links-container"></div>
      </div>
    `,
    didOpen: () => {
      renderLinksInput('swal-edit-ind-links-container', item.linkLoja || '');
    },
    showCancelButton: true,
    confirmButtonText: 'Salvar',
    cancelButtonText: 'Cancelar',
    preConfirm: () => {
      const novoItem = document.getElementById('swal-edit-ind-item').value;
      const valorInput = document.getElementById('swal-edit-ind-valor').value;
      const valor =
        parseFloat(valorInput.replace('R$ ', '').replace(/\./g, '').replace(',', '.')) || 0;
      const tamanhoEspecificacao = document.getElementById('swal-edit-ind-desc').value;
      const linkLoja = getLinksValues('swal-edit-ind-links-container');

      if (!novoItem) {
        Swal.showValidationMessage('O nome do item é obrigatório!');
        return false;
      }
      return { item: novoItem, valor, tamanhoEspecificacao, linkLoja };
    }
  });

  if (formValues) {
    try {
      await fetch(`${apiUrl}/${kit._id}`, {
        method: 'PUT',
        headers: getAuthHeaders(),
        body: JSON.stringify({ itens: [formValues], nomeKit: formValues.item })
      });
      Swal.fire('Atualizado!', 'Item modificado.', 'success');
      fetchPresentes();
    } catch (e) {
      Swal.fire('Erro', 'Falha ao conectar.', 'error');
    }
  }
};

const adicionarSubItem = async (kit) => {
  const { value: formValues } = await Swal.fire({
    title: 'Adicionar Item ao Kit',
    html: `
      <div class="swal-form-group">
        <label class="swal-form-label" for="swal-sub-item">Item</label>
        <input id="swal-sub-item" class="swal2-input" placeholder="Nome do item">
      </div>
      <div class="swal-form-group">
        <label class="swal-form-label" for="swal-sub-valor">Valor aproximado (R$)</label>
        <input id="swal-sub-valor" type="text" oninput="window.formatarMoeda(this)" class="swal2-input" placeholder="R$ 0,00">
      </div>
      <div class="swal-form-group">
        <label class="swal-form-label" for="swal-sub-desc">Descrição / Tamanho</label>
        <input id="swal-sub-desc" class="swal2-input" placeholder="Opcional">
      </div>
      <div class="swal-form-group" style="margin-bottom: 0;">
        <label class="swal-form-label">Links da loja</label>
        <div id="swal-sub-links-container"></div>
      </div>
    `,
    didOpen: () => {
      renderLinksInput('swal-sub-links-container', '');
    },
    showCancelButton: true,
    confirmButtonText: 'Adicionar',
    cancelButtonText: 'Cancelar',
    preConfirm: () => {
      const item = document.getElementById('swal-sub-item').value;
      const valorInput = document.getElementById('swal-sub-valor').value;
      const valor =
        parseFloat(valorInput.replace('R$ ', '').replace(/\./g, '').replace(',', '.')) || 0;
      const tamanhoEspecificacao = document.getElementById('swal-sub-desc').value;
      const linkLoja = getLinksValues('swal-sub-links-container');

      if (!item) {
        Swal.showValidationMessage('O nome do item é obrigatório!');
        return false;
      }
      return { item, valor, tamanhoEspecificacao, linkLoja };
    }
  });

  if (formValues) {
    try {
      const novosItens = [...(kit.itens || []), formValues];
      await fetch(`${apiUrl}/${kit._id}`, {
        method: 'PUT',
        headers: getAuthHeaders(),
        body: JSON.stringify({ itens: novosItens })
      });
      fetchPresentes();
    } catch (e) {
      Swal.fire('Erro', 'Falha ao salvar.', 'error');
    }
  }
};

const deletarSubItem = async (kit, idx) => {
  const confirm = await Swal.fire({
    title: 'Apagar item?',
    text: 'Remover este item do kit?',
    icon: 'warning',
    showCancelButton: true,
    confirmButtonText: 'Sim, apagar',
    cancelButtonText: 'Cancelar'
  });
  if (confirm.isConfirmed) {
    try {
      const novosItens = kit.itens.filter((_, i) => i !== idx);
      await fetch(`${apiUrl}/${kit._id}`, {
        method: 'PUT',
        headers: getAuthHeaders(),
        body: JSON.stringify({ itens: novosItens })
      });
      fetchPresentes();
    } catch (e) {
      Swal.fire('Erro', 'Falha ao apagar.', 'error');
    }
  }
};

const deletarPresente = async (id) => {
  const confirm = await Swal.fire({
    title: 'Apagar pedido inteiro?',
    text: 'Isso removerá todos os itens deste pedido.',
    icon: 'warning',
    showCancelButton: true,
    confirmButtonText: 'Sim, apagar',
    cancelButtonText: 'Cancelar'
  });
  if (confirm.isConfirmed) {
    try {
      await fetch(`${apiUrl}/${id}`, { method: 'DELETE', headers: getAuthHeaders() });
      fetchPresentes();
    } catch (error) {
      Swal.fire('Erro', 'Não foi possível apagar.', 'error');
    }
  }
};
</script>

<style scoped>
.hero-presentes {
  background-image: url('/img/presentes.jpg');
}

.presentes-hero-row {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 20px;
  flex-wrap: wrap;
}

.presentes-hero-actions {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}

.hero-secondary-btn {
  background: rgba(18, 6, 10, 0.72);
  backdrop-filter: blur(10px);
  border-color: var(--border-medium);
  color: var(--text-primary);
  border-radius: var(--radius-pill);
  padding: 13px 20px;
}

/* Filter Bar */
.filter-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  padding: 14px 16px;
  margin-bottom: 24px;
}

.family-chips {
  display: flex;
  align-items: center;
  gap: 8px;
  overflow-x: auto;
  padding-bottom: 2px;
  scrollbar-width: thin;
  flex: 1;
  min-width: 0;
}

.chip-count {
  font-size: 0.72rem;
  font-weight: 700;
  padding: 1px 6px;
  border-radius: 999px;
  background: rgba(0, 0, 0, 0.25);
}

.filter-pill.is-active .chip-count {
  background: rgba(34, 8, 13, 0.16);
  color: #22080d;
}

.filter-select-wrap {
  width: 220px;
  flex-shrink: 0;
}

.filter-select {
  padding: 10px 38px 10px 14px;
  font-size: 0.88rem;
}

/* People Stack */
.people-stack {
  display: flex;
  flex-direction: column;
  gap: 22px;
}

.person-card {
  overflow: hidden;
  padding: 0;
}

.person-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  flex-wrap: wrap;
  padding: 20px 24px;
  background: linear-gradient(90deg, rgba(235, 198, 118, 0.08) 0%, rgba(255, 245, 232, 0.02) 100%);
  border-bottom: 1px solid var(--border-subtle);
}

.person-identity {
  display: flex;
  align-items: center;
  gap: 14px;
}

.person-name-row {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}

.person-name {
  margin: 0;
  font-size: 1.42rem;
  font-weight: 700;
  color: var(--text-primary);
  line-height: 1.15;
}

.me-badge {
  font-size: 0.72rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  padding: 3px 9px;
  border-radius: var(--radius-pill);
  background: var(--emerald-soft);
  border: 1px solid var(--emerald-border);
  color: #84e6bc;
}

.person-meta {
  margin: 3px 0 0;
  font-size: 0.84rem;
  color: var(--text-muted);
}

.person-owner-actions {
  display: flex;
  gap: 8px;
}

.btn-compact {
  padding: 7px 13px;
  font-size: 0.82rem;
  border-radius: var(--radius-sm);
}

.person-body {
  padding: 22px 24px;
}

.person-empty {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 24px 16px;
  border-radius: var(--radius-md);
  border: 1px dashed var(--border-subtle);
  color: var(--text-muted);
  font-size: 0.9rem;
  text-align: center;
}

/* Wishes Grid */
.wishes-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 16px;
}

.wish-card {
  display: flex;
  flex-direction: column;
  padding: 18px;
  border-radius: var(--radius-lg);
  background: rgba(16, 6, 9, 0.56);
  border: 1px solid var(--border-subtle);
  transition: transform var(--transition-base), border-color var(--transition-base), box-shadow var(--transition-base);
}

.wish-card:hover {
  transform: translateY(-2px);
  border-color: var(--border-medium);
  box-shadow: 0 12px 26px rgba(0, 0, 0, 0.3);
}

.wish-card.is-kit {
  background: linear-gradient(155deg, rgba(223, 186, 102, 0.09) 0%, rgba(18, 6, 10, 0.72) 55%);
  border-color: rgba(235, 198, 118, 0.3);
}

.wish-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  margin-bottom: 12px;
}

.wish-type-badge {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 4px 10px;
  border-radius: var(--radius-pill);
  font-size: 0.72rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.wish-type-badge.is-gold {
  background: rgba(235, 198, 118, 0.16);
  border: 1px solid rgba(235, 198, 118, 0.36);
  color: var(--gold-200);
}

.wish-type-badge.is-subtle {
  background: rgba(255, 245, 232, 0.07);
  border: 1px solid var(--border-subtle);
  color: var(--text-secondary);
}

.wish-owner-controls {
  display: flex;
  gap: 6px;
}

.kit-title {
  margin: 0 0 12px;
  font-family: var(--font-display);
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--text-primary);
}

.kit-total-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 13px;
  margin-bottom: 14px;
  border-radius: var(--radius-sm);
  background: rgba(62, 181, 132, 0.12);
  border: 1px solid var(--emerald-border);
}

.kit-total-label {
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--text-secondary);
}

.kit-total-value {
  font-size: 1.05rem;
  font-weight: 800;
  color: #84e6bc;
}

.wish-items {
  display: flex;
  flex-direction: column;
  gap: 10px;
  flex: 1;
}

.sub-item-card {
  position: relative;
  padding: 12px 14px;
  border-radius: var(--radius-md);
  background: rgba(255, 245, 232, 0.045);
  border: 1px solid rgba(246, 224, 174, 0.12);
}

.sub-item-remove {
  position: absolute;
  top: 8px;
  right: 8px;
  width: 24px;
  height: 24px;
  border-radius: 7px;
  border: none;
  background: transparent;
  color: var(--text-muted);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all var(--transition-fast);
}

.sub-item-remove:hover {
  background: var(--ruby-soft);
  color: #ff9ba3;
}

.single-item-body {
  display: flex;
  flex-direction: column;
}

.item-head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 10px;
  padding-right: 22px;
}

.single-item-body .item-head {
  padding-right: 0;
}

.item-name {
  margin: 0;
  font-family: var(--font-sans);
  font-size: 1rem;
  font-weight: 700;
  color: var(--text-primary);
  line-height: 1.35;
}

.single-item-body .item-name {
  font-family: var(--font-display);
  font-size: 1.2rem;
}

.price-pill {
  flex-shrink: 0;
  padding: 3px 9px;
  border-radius: var(--radius-pill);
  font-size: 0.8rem;
  font-weight: 700;
  background: var(--emerald-soft);
  border: 1px solid var(--emerald-border);
  color: #84e6bc;
}

.item-desc {
  margin: 7px 0 0;
  font-size: 0.86rem;
  color: var(--text-secondary);
  line-height: 1.45;
}

.store-links {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
  margin-top: 11px;
}

.store-link-pill {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 12px;
  border-radius: var(--radius-pill);
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--gold-200);
  background: rgba(235, 198, 118, 0.12);
  border: 1px solid rgba(235, 198, 118, 0.3);
  text-decoration: none;
  transition: all var(--transition-fast);
}

.store-link-pill:hover {
  background: var(--grad-gold);
  color: #23090e;
  border-color: transparent;
}

.add-subitem-btn {
  margin-top: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 7px;
  width: 100%;
  padding: 10px;
  border-radius: var(--radius-md);
  background: rgba(62, 181, 132, 0.08);
  border: 1.5px dashed var(--emerald-border);
  color: #84e6bc;
  font-size: 0.86rem;
  font-weight: 600;
  cursor: pointer;
  transition: all var(--transition-fast);
}

.add-subitem-btn:hover {
  background: rgba(62, 181, 132, 0.16);
  border-color: var(--emerald-400);
}

@media (max-width: 720px) {
  .filter-bar {
    flex-direction: column;
    align-items: stretch;
  }

  .filter-select-wrap {
    width: 100%;
  }

  .person-header {
    padding: 16px 18px;
  }

  .person-body {
    padding: 16px 18px;
  }

  .wishes-grid {
    grid-template-columns: 1fr;
  }

  .fab-btn {
    padding: 10px 15px;
    font-size: 0.82rem;
  }
}
</style>
