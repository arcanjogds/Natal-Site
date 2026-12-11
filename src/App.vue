<template>
  <!-- NOTA DE SEGURANÇA: O CSP agora é gerenciado pelo vercel.json via HTTP Headers para maior segurança -->
  <div class="snow-container" aria-hidden="true">
    <div
      class="snowflake"
      v-for="(flake, idx) in snowflakes"
      :key="idx"
      :style="flake"
    ></div>
  </div>

  <!-- ========================================================
       TELA DE LOGIN INICIAL
       ======================================================== -->
  <div v-if="!nomeSalvo && !isAdmin" class="login-stage">
    <div class="login-backdrop" aria-hidden="true"></div>

    <div class="login-card glass-panel">
      <button
        @click="openAdmin"
        class="btn-icon login-admin-btn"
        title="Acesso Administrativo"
        aria-label="Acesso Administrativo"
      >
        <AppIcon name="lock" :size="16" />
      </button>

      <div class="login-emblem">
        <AppIcon name="tree" :size="28" />
      </div>

      <span class="hero-eyebrow login-eyebrow">
        <AppIcon name="sparkles" :size="13" />
        Família Silva · Edição 2026
      </span>

      <h1 class="login-title">Natal 2026</h1>
      <p class="login-subtitle">
        Escolha seu nome para acessar o Amigo Secreto, o cardápio da ceia e a vitrine de presentes.
      </p>

      <div class="login-form">
        <div class="form-group">
          <label for="login-select" class="form-label">Quem é você?</label>
          <select
            id="login-select"
            v-model="nomeSelecionadoGlobally"
            class="field-select"
            :disabled="loadingParticipants && participants.length === 0"
          >
            <option value="" disabled>
              {{ loadingParticipants && participants.length === 0 ? 'Carregando família...' : 'Selecione seu nome...' }}
            </option>
            <option v-for="p in participants" :key="p.name" :value="p.name">
              {{ p.name }}
            </option>
          </select>
        </div>

        <Transition name="fade-slide">
          <div v-if="nomeSelecionadoGlobally" class="form-group">
            <label for="login-pass" class="form-label">Sua senha</label>
            <div class="password-field">
              <input
                id="login-pass"
                :type="mostrarSenha ? 'text' : 'password'"
                v-model="senhaInput"
                placeholder="Digite sua senha pessoal"
                class="field-input password-input"
                autocomplete="current-password"
                @keyup.enter="fazerLogin"
              />
              <button
                type="button"
                class="password-toggle"
                @click="mostrarSenha = !mostrarSenha"
                :title="mostrarSenha ? 'Ocultar senha' : 'Mostrar senha'"
                :aria-label="mostrarSenha ? 'Ocultar senha' : 'Mostrar senha'"
              >
                <AppIcon :name="mostrarSenha ? 'eye-off' : 'eye'" :size="17" />
              </button>
            </div>
          </div>
        </Transition>

        <button
          @click="fazerLogin"
          class="btn-gold login-submit"
          :disabled="!nomeSelecionadoGlobally || !senhaInput || loggingIn"
        >
          <span>{{ loggingIn ? 'Entrando...' : 'Entrar na celebração' }}</span>
          <AppIcon name="arrow-right" :size="18" />
        </button>
      </div>
    </div>
  </div>

  <!-- ========================================================
       TELA DO ADMINISTRADOR
       ======================================================== -->
  <div v-else-if="isAdmin" class="app-shell">
    <header class="app-header">
      <div class="app-header-inner">
        <div class="brand">
          <div class="brand-mark is-admin">
            <AppIcon name="shield" :size="19" />
          </div>
          <div class="brand-text">
            <span class="brand-title">Painel Admin</span>
            <span class="brand-sub">Natal 2026 · Gestão</span>
          </div>
        </div>

        <button @click="sairAdmin" class="btn-ghost">
          <AppIcon name="arrow-left" :size="16" />
          <span>Voltar ao site</span>
        </button>
      </div>
    </header>

    <main class="app-main">
      <div class="glass-panel admin-workspace">
        <nav class="admin-tabs" aria-label="Seções administrativas">
          <a
            href="?adminTab=sorteio"
            @click.prevent="adminTab = 'sorteio'"
            class="admin-tab"
            :class="{ 'is-active': adminTab === 'sorteio' }"
          >
            <AppIcon name="gift" :size="16" />
            <span>Sorteio</span>
            <span class="tab-count">{{ adminParticipants.length }}</span>
          </a>
          <a
            href="?adminTab=senhas"
            @click.prevent="adminTab = 'senhas'"
            class="admin-tab"
            :class="{ 'is-active': adminTab === 'senhas' }"
          >
            <AppIcon name="key" :size="16" />
            <span>Senhas</span>
          </a>
          <a
            href="?adminTab=presentes"
            @click.prevent="adminTab = 'presentes'"
            class="admin-tab"
            :class="{ 'is-active': adminTab === 'presentes' }"
          >
            <AppIcon name="shopping-bag" :size="16" />
            <span>Presentes</span>
            <span class="tab-count">{{ adminPresentes.length }}</span>
          </a>
          <a
            href="?adminTab=ceia"
            @click.prevent="adminTab = 'ceia'"
            class="admin-tab"
            :class="{ 'is-active': adminTab === 'ceia' }"
          >
            <AppIcon name="utensils" :size="16" />
            <span>Cardápio</span>
            <span class="tab-count">{{ adminCeia.length }}</span>
          </a>
        </nav>

        <!-- ADMIN: SORTEIO -->
        <div v-if="adminTab === 'sorteio'" class="admin-section">
          <div class="admin-section-head">
            <div>
              <h2 class="admin-heading">Participantes do Sorteio</h2>
              <p class="admin-desc">Adicione familiares, pause quem não participa este ano ou gere um novo sorteio oficial.</p>
            </div>
          </div>

          <div class="admin-add-bar">
            <input
              v-model="novoParticipanteNome"
              placeholder="Nome do novo participante..."
              class="field-input"
              @keyup.enter="adminAdicionarParticipante"
            />
            <button @click="adminAdicionarParticipante" class="btn-emerald admin-add-btn">
              <AppIcon name="plus" :size="17" />
              <span>Adicionar</span>
            </button>
          </div>

          <div class="table-wrap">
            <table class="admin-table">
              <thead>
                <tr>
                  <th>Participante</th>
                  <th>Status</th>
                  <th style="width: 140px; text-align: right;">Ações</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="p in sortedAdminParticipantsSorteio" :key="p._id">
                  <td>
                    <div class="table-person">
                      <span class="avatar-badge is-sm" :class="{ 'is-muted': !p.isActive }">
                        {{ getInitials(p.name) }}
                      </span>
                      <span :class="{ 'text-inactive': !p.isActive }" class="table-person-name">
                        {{ p.name }}
                      </span>
                    </div>
                  </td>
                  <td>
                    <div class="status-pills">
                      <span v-if="p.isActive" class="status-pill is-emerald">Ativo</span>
                      <span v-else class="status-pill is-muted">Inativo</span>
                      <span v-if="p.isActive && p.hasSeen" class="status-pill is-gold" title="Já viu quem tirou no sorteio">
                        <AppIcon name="eye" :size="12" />
                        Já viu
                      </span>
                    </div>
                  </td>
                  <td>
                    <div class="table-actions">
                      <button
                        @click="adminToggleAtivo(p)"
                        class="btn-icon"
                        :class="p.isActive ? 'is-gold' : 'is-emerald'"
                        :title="p.isActive ? 'Desativar Participante' : 'Ativar Participante'"
                      >
                        <AppIcon :name="p.isActive ? 'pause' : 'play'" :size="15" />
                      </button>
                      <button
                        @click="adminEditarParticipante(p)"
                        class="btn-icon"
                        title="Editar Nome"
                      >
                        <AppIcon name="edit" :size="15" />
                      </button>
                      <button
                        @click="adminDeletarParticipante(p)"
                        class="btn-icon is-danger"
                        title="Apagar Permanentemente"
                      >
                        <AppIcon name="trash" :size="15" />
                      </button>
                    </div>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>

          <div class="shuffle-callout">
            <div class="shuffle-callout-text">
              <h3>Novo Sorteio Oficial</h3>
              <p>Redefine o amigo secreto de todos e gera novos pares aleatórios apenas entre os participantes ativos.</p>
            </div>
            <button @click="regerarSorteio" class="btn-gold">
              <AppIcon name="refresh" :size="17" />
              <span>Gerar Sorteio Oficial</span>
            </button>
          </div>
        </div>

        <!-- ADMIN: SENHAS -->
        <div v-if="adminTab === 'senhas'" class="admin-section">
          <div class="admin-section-head">
            <div>
              <h2 class="admin-heading">Participantes e Senhas</h2>
              <p class="admin-desc">Consulte ou redefina a senha de acesso de qualquer familiar.</p>
            </div>
          </div>

          <div class="table-wrap">
            <table class="admin-table">
              <thead>
                <tr>
                  <th>Nome</th>
                  <th>Senha Atual</th>
                  <th>Status da Senha</th>
                  <th style="text-align: right;">Ação</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="p in sortedAdminParticipantsSenhas" :key="p._id">
                  <td>
                    <div class="table-person">
                      <span class="table-person-name" :class="{ 'text-inactive': p.isActive === false }">
                        {{ p.name }}
                      </span>
                      <span v-if="p.name === nomeSalvo" class="status-pill is-gold">Admin</span>
                      <span v-if="p.isActive === false" class="status-pill is-muted">Inativo</span>
                    </div>
                  </td>
                  <td>
                    <code class="password-code">{{ p.password }}</code>
                  </td>
                  <td>
                    <span v-if="p.passwordChanged" class="status-pill is-emerald">
                      <AppIcon name="check" :size="12" />
                      Personalizada
                    </span>
                    <span v-else class="status-pill is-muted">Padrão</span>
                  </td>
                  <td style="text-align: right;">
                    <button @click="adminAlterarSenha(p.name)" class="btn-ghost btn-sm">
                      <AppIcon name="key" :size="14" />
                      <span>Alterar</span>
                    </button>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <!-- ADMIN: PRESENTES -->
        <div v-if="adminTab === 'presentes'" class="admin-section">
          <div class="admin-section-head">
            <div>
              <h2 class="admin-heading">Gerenciar Presentes</h2>
              <p class="admin-desc">Selecione pedidos específicos para remover ou limpe toda a vitrine.</p>
            </div>
            <div class="admin-bulk-actions">
              <button @click="deletarPresentesSelecionados" class="btn-danger-soft">
                <AppIcon name="trash" :size="14" />
                <span>Apagar Selecionados ({{ adminPresentesSelecionadosCount }})</span>
              </button>
              <button @click="deletarTodosPresentes" class="btn-danger-solid">
                <span>Apagar Todos</span>
              </button>
            </div>
          </div>

          <div v-if="adminPresentes.length === 0" class="empty-state">
            <AppIcon name="shopping-bag" :size="30" />
            <p>Nenhum presente cadastrado no momento.</p>
          </div>

          <div v-else class="admin-checklist">
            <label
              v-for="p in adminPresentes"
              :key="p._id"
              class="admin-check-row"
              :class="{ 'is-checked': p.selecionado }"
            >
              <input type="checkbox" v-model="p.selecionado" class="custom-checkbox" />
              <div class="admin-check-body">
                <div class="admin-check-top">
                  <strong class="admin-check-owner">{{ p.nomeFamiliar }}</strong>
                  <span class="status-pill is-gold" v-if="p.isKit !== false">Kit</span>
                  <span class="status-pill is-muted" v-else>Individual</span>
                </div>
                <p class="admin-check-detail">
                  {{ formatAdminPresente(p) }}
                </p>
              </div>
            </label>
          </div>
        </div>

        <!-- ADMIN: CARDÁPIO -->
        <div v-if="adminTab === 'ceia'" class="admin-section">
          <div class="admin-section-head">
            <div>
              <h2 class="admin-heading">Gerenciar Cardápio</h2>
              <p class="admin-desc">Remova pratos duplicados ou limpe o cardápio da ceia.</p>
            </div>
            <div class="admin-bulk-actions">
              <button @click="deletarCeiaSelecionada" class="btn-danger-soft">
                <AppIcon name="trash" :size="14" />
                <span>Apagar Selecionados ({{ adminCeiaSelecionadaCount }})</span>
              </button>
              <button @click="deletarTodaCeia" class="btn-danger-solid">
                <span>Apagar Todos</span>
              </button>
            </div>
          </div>

          <div v-if="adminCeia.length === 0" class="empty-state">
            <AppIcon name="utensils" :size="30" />
            <p>Nenhum prato cadastrado no cardápio.</p>
          </div>

          <div v-else class="admin-checklist">
            <label
              v-for="c in adminCeia"
              :key="c._id"
              class="admin-check-row"
              :class="{ 'is-checked': c.selecionado }"
            >
              <input type="checkbox" v-model="c.selecionado" class="custom-checkbox" />
              <div class="admin-check-body">
                <div class="admin-check-top">
                  <strong class="admin-check-owner">{{ c.nomePrato }}</strong>
                  <span class="status-pill is-gold">{{ c.categoria }}</span>
                </div>
                <p class="admin-check-detail">
                  Responsáveis: {{ formatAdminResponsaveis(c) }}
                </p>
              </div>
            </label>
          </div>
        </div>
      </div>
    </main>
  </div>

  <!-- ========================================================
       SITE PRINCIPAL (AUTENTICADO)
       ======================================================== -->
  <div v-else class="app-shell">
    <header class="app-header">
      <div class="app-header-inner">
        <!-- Brand -->
        <div class="brand">
          <div class="brand-mark">
            <AppIcon name="tree" :size="19" />
          </div>
          <div class="brand-text">
            <span class="brand-title">Natal 2026</span>
            <span class="brand-sub">Família Silva</span>
          </div>
        </div>

        <!-- Desktop Navigation -->
        <nav class="nav-segmented nav-desktop" aria-label="Navegação principal">
          <a
            href="?tab=sorteio"
            @click.prevent="activeTab = 'sorteio'"
            class="nav-pill"
            :class="{ 'is-active': activeTab === 'sorteio' }"
          >
            <AppIcon name="gift" :size="16" />
            <span>Amigo Secreto</span>
          </a>
          <a
            href="?tab=ceia"
            @click.prevent="activeTab = 'ceia'"
            class="nav-pill"
            :class="{ 'is-active': activeTab === 'ceia' }"
          >
            <AppIcon name="utensils" :size="16" />
            <span>Cardápio</span>
          </a>
          <a
            href="?tab=presentes"
            @click.prevent="activeTab = 'presentes'"
            class="nav-pill"
            :class="{ 'is-active': activeTab === 'presentes' }"
          >
            <AppIcon name="shopping-bag" :size="16" />
            <span>Presentes</span>
          </a>
        </nav>

        <!-- User Controls -->
        <div class="user-bar">
          <div class="user-chip" :title="`Conectado como ${nomeSalvo}`">
            <span class="avatar-badge is-sm">{{ getInitials(nomeSalvo) }}</span>
            <span class="user-name">{{ nomeSalvo }}</span>
          </div>

          <button
            @click="abrirPerfil"
            class="btn-icon"
            title="Alterar Senha"
            aria-label="Alterar Senha"
          >
            <AppIcon name="key" :size="16" />
          </button>

          <button
            v-if="nomeSalvo === 'Guilherme'"
            @click="openAdmin"
            class="btn-icon is-gold"
            title="Painel do Administrador"
            aria-label="Painel do Administrador"
          >
            <AppIcon name="shield" :size="16" />
          </button>

          <button
            @click="trocarUsuario"
            class="btn-icon is-danger"
            title="Sair da conta"
            aria-label="Sair da conta"
          >
            <AppIcon name="log-out" :size="16" />
          </button>
        </div>
      </div>

      <!-- Mobile Navigation -->
      <nav class="nav-segmented nav-mobile" aria-label="Navegação principal">
        <a
          href="?tab=sorteio"
          @click.prevent="activeTab = 'sorteio'"
          class="nav-pill"
          :class="{ 'is-active': activeTab === 'sorteio' }"
        >
          <AppIcon name="gift" :size="16" />
          <span>Sorteio</span>
        </a>
        <a
          href="?tab=ceia"
          @click.prevent="activeTab = 'ceia'"
          class="nav-pill"
          :class="{ 'is-active': activeTab === 'ceia' }"
        >
          <AppIcon name="utensils" :size="16" />
          <span>Cardápio</span>
        </a>
        <a
          href="?tab=presentes"
          @click.prevent="activeTab = 'presentes'"
          class="nav-pill"
          :class="{ 'is-active': activeTab === 'presentes' }"
        >
          <AppIcon name="shopping-bag" :size="16" />
          <span>Presentes</span>
        </a>
      </nav>
    </header>

    <main class="app-main">
      <Transition name="fade-slide" mode="out-in">
        <!-- ABA: AMIGO SECRETO -->
        <section v-if="activeTab === 'sorteio'" key="sorteio" class="sorteio-view">
          <div class="section-hero hero-sorteio">
            <div class="hero-row">
              <div>
                <span class="hero-eyebrow">
                  <AppIcon name="sparkles" :size="13" />
                  Sorteio Oficial
                </span>
                <h1 class="hero-title">Amigo Secreto</h1>
                <p class="hero-subtitle">
                  Olá, <strong>{{ nomeSalvo }}</strong>! Descubra em sigilo quem você vai presentear neste Natal.
                </p>
              </div>
              <div class="hero-stat-card" v-if="participants.length > 0">
                <span class="hero-stat-value tabular-nums">{{ totalJaViram }}/{{ participants.length }}</span>
                <span class="hero-stat-label">já descobriram</span>
              </div>
            </div>
          </div>

          <!-- PALCO DE REVELAÇÃO -->
          <div class="reveal-stage glass-panel">
            <!-- Estado 1: Já tirou anteriormente (oculto por privacidade) -->
            <div v-if="amigoSorteadoCache && !revealedName" class="reveal-box">
              <div class="reveal-orb is-ready">
                <AppIcon name="lock" :size="32" />
              </div>
              <span class="stage-tag">Resultado salvo com segurança</span>
              <h2 class="reveal-heading">Seu amigo secreto está guardado!</h2>
              <p class="reveal-copy">
                Por privacidade, mantemos o nome oculto enquanto você navega. Toque abaixo quando estiver longe de olhares curiosos.
              </p>
              <button @click="mostrarAmigoSorteadoCache" class="btn-gold btn-reveal-cta">
                <AppIcon name="eye" :size="19" />
                <span>Ver meu resultado novamente</span>
              </button>
            </div>

            <!-- Estado 2: Ainda não revelou -->
            <div v-else-if="!revealedName" class="reveal-box">
              <div class="reveal-orb is-pulse">
                <AppIcon name="gift" :size="34" />
              </div>
              <span class="stage-tag">Hora da surpresa</span>
              <h2 class="reveal-heading">Pronto para descobrir?</h2>
              <p class="reveal-copy">
                Certifique-se de que ninguém está olhando para sua tela e clique no botão para abrir seu envelope secreto.
              </p>
              <button @click="revealSecretSanta" class="btn-gold btn-reveal-cta">
                <AppIcon name="sparkles" :size="19" />
                <span>Revelar meu Amigo Secreto</span>
              </button>
            </div>

            <!-- Estado 3: Nome Revelado -->
            <div v-else class="reveal-box is-celebrating">
              <div class="celebration-sparkles" aria-hidden="true">
                <span v-for="n in 10" :key="n" class="spark-dot" :class="`spark-${n}`"></span>
              </div>

              <span class="hero-eyebrow">
                <AppIcon name="sparkles" :size="13" />
                Segredo Revelado
              </span>
              <p class="drawn-label">Neste Natal, você vai presentear:</p>

              <div class="drawn-name-frame">
                <span class="drawn-name">{{ revealedName }}</span>
              </div>

              <div class="reveal-actions">
                <a
                  :href="`?tab=presentes&user=${revealedName}`"
                  @click.prevent="irParaPresentes(revealedName)"
                  class="btn-gold"
                >
                  <AppIcon name="shopping-bag" :size="18" />
                  <span>Ver lista de presentes de {{ revealedName }}</span>
                </a>

                <button @click="resetView" class="btn-ghost">
                  <AppIcon name="eye-off" :size="17" />
                  <span>Ocultar resultado</span>
                </button>
              </div>
            </div>
          </div>

          <!-- PROGRESSO & PARTICIPANTES PENDENTES -->
          <div v-if="!revealedName && participants.length > 0" class="progress-card glass-card">
            <div class="progress-head">
              <div class="progress-title-group">
                <AppIcon name="users" :size="18" class="gold-icon" />
                <h3>Progresso do Sorteio</h3>
              </div>
              <span class="progress-ratio tabular-nums">
                {{ percentualSorteio }}% concluído
              </span>
            </div>

            <div class="progress-track" role="progressbar" :aria-valuenow="percentualSorteio" aria-valuemin="0" aria-valuemax="100">
              <div class="progress-fill" :style="{ width: `${percentualSorteio}%` }"></div>
            </div>

            <div v-if="participantesPendentes.length > 0" class="pending-area">
              <p class="pending-label">
                Ainda faltam descobrir ({{ participantesPendentes.length }}):
              </p>
              <div class="pending-chips">
                <span v-for="p in participantesPendentes" :key="p.name" class="pending-chip">
                  <span class="pending-dot">{{ getInitials(p.name) }}</span>
                  <span>{{ p.name }}</span>
                </span>
              </div>
            </div>

            <div v-else class="all-done-banner">
              <AppIcon name="check-circle" :size="20" />
              <span>Todos os participantes já descobriram seu Amigo Secreto!</span>
            </div>
          </div>
        </section>

        <!-- ABA: CARDÁPIO DA CEIA -->
        <section v-else-if="activeTab === 'ceia'" key="ceia">
          <Ceia :participants="participants" :usuario-atual="nomeSalvo" />
        </section>

        <!-- ABA: VITRINE DE PRESENTES -->
        <section v-else-if="activeTab === 'presentes'" key="presentes">
          <Presentes
            :participants="participants"
            :usuario-atual="nomeSalvo"
            :filtro-inicial="filtroPresentesInicial"
          />
        </section>
      </Transition>
    </main>
  </div>
</template>

<script setup>
import { ref, onMounted, watch, computed } from 'vue';
import Swal from 'sweetalert2';
import AppIcon from './components/AppIcon.vue';
import Ceia from './components/Ceia.vue';
import Presentes from './components/Presentes.vue';

// Flocos pré-gerados uma única vez (evita reinício em cada atualização reativa)
const snowflakes = Array.from({ length: 34 }, (_, i) => {
  const size = i % 5 === 0 ? Math.random() * 6 + 5 : Math.random() * 4 + 2;
  const isForeground = size > 6.5;
  return {
    left: `${(Math.random() * 100).toFixed(2)}vw`,
    width: `${size.toFixed(1)}px`,
    height: `${size.toFixed(1)}px`,
    animationDuration: `${(Math.random() * 8 + 7).toFixed(2)}s`,
    animationDelay: `${(Math.random() * -12).toFixed(2)}s`,
    opacity: (isForeground ? Math.random() * 0.35 + 0.25 : Math.random() * 0.45 + 0.15).toFixed(2),
    filter: isForeground ? 'blur(1.5px)' : 'none'
  };
});

const getInitials = (name) => {
  if (!name) return '?';
  const parts = name.trim().split(/\s+/);
  if (parts.length === 1) return parts[0].slice(0, 2).toUpperCase();
  return (parts[0][0] + parts[parts.length - 1][0]).toUpperCase();
};

const BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:3000';

const activeTab = ref(localStorage.getItem('activeTab') || 'sorteio');

watch(activeTab, (newTab) => {
  localStorage.setItem('activeTab', newTab);
  const url = new URL(window.location);
  url.searchParams.set('tab', newTab);
  window.history.pushState({}, '', url);
});

const participants = ref([]);
const loadingParticipants = ref(true);
const loggingIn = ref(false);
const revealedName = ref('');
const isAdmin = ref(false);
const adminTab = ref(localStorage.getItem('adminTab') || 'sorteio');
const mostrarSenha = ref(false);

watch(adminTab, (newTab) => {
  localStorage.setItem('adminTab', newTab);
  const url = new URL(window.location);
  url.searchParams.set('adminTab', newTab);
  window.history.pushState({}, '', url);
});

const adminNamesList = ref('');
const adminParticipants = ref([]);
const adminPresentes = ref([]);
const adminCeia = ref([]);
const novoParticipanteNome = ref('');

const participantesPendentes = computed(() =>
  participants.value.filter((p) => !p.hasSeen)
);

const totalJaViram = computed(() =>
  participants.value.filter((p) => p.hasSeen).length
);

const percentualSorteio = computed(() => {
  if (participants.value.length === 0) return 0;
  return Math.round((totalJaViram.value / participants.value.length) * 100);
});

const adminPresentesSelecionadosCount = computed(() =>
  adminPresentes.value.filter((p) => p.selecionado).length
);

const adminCeiaSelecionadaCount = computed(() =>
  adminCeia.value.filter((c) => c.selecionado).length
);

const formatAdminPresente = (p) => {
  if (p.itens && p.itens.length > 0) {
    const nomes = p.itens.map((it) => it.item).filter(Boolean).join(', ');
    const total = p.itens.reduce((acc, it) => acc + (it.valor || 0), 0);
    const titulo = p.isKit !== false && p.nomeKit ? `${p.nomeKit}: ${nomes}` : nomes;
    return total > 0
      ? `${titulo} · Total: R$ ${total.toFixed(2).replace('.', ',')}`
      : titulo;
  }
  const extra = [
    p.valor ? `Valor: ${p.valor}` : '',
    p.tamanhoEspecificacao ? `(${p.tamanhoEspecificacao})` : ''
  ].filter(Boolean).join(' ');
  return `${p.nomeKit || p.item || 'Pedido sem título'}${extra ? ' ' + extra : ''}`;
};

const formatAdminResponsaveis = (c) => {
  if (Array.isArray(c.responsaveis) && c.responsaveis.length > 0) {
    return c.responsaveis.map((r) => `${r.nome} (${r.quantidade || 1}x)`).join(', ');
  }
  return c.responsavel || 'Ninguém ainda';
};

const sortedAdminParticipantsSorteio = computed(() => {
  return [...adminParticipants.value].sort((a, b) => {
    if (a.isActive && !b.isActive) return -1;
    if (!a.isActive && b.isActive) return 1;
    return a.name.localeCompare(b.name);
  });
});

const sortedAdminParticipantsSenhas = computed(() => {
  return [...adminParticipants.value].sort((a, b) => {
    if (a.name === nomeSalvo.value && b.name !== nomeSalvo.value) return -1;
    if (b.name === nomeSalvo.value && a.name !== nomeSalvo.value) return 1;
    if (a.isActive && !b.isActive) return -1;
    if (!a.isActive && b.isActive) return 1;
    return a.name.localeCompare(b.name);
  });
});

const nomeSalvo = ref('');
const amigoSorteadoCache = ref('');
const senhaInput = ref('');
const nomeSelecionadoGlobally = ref('');
const filtroPresentesInicial = ref('');
const adminPass = ref('');

const irParaPresentes = (nome) => {
  filtroPresentesInicial.value = nome;
  activeTab.value = 'presentes';
};

const fetchParticipants = async () => {
  try {
    loadingParticipants.value = true;
    const res = await fetch(`${BASE_URL}/api/participants`);
    participants.value = await res.json();

    if (nomeSalvo.value) {
      const me = participants.value.find((p) => p.name === nomeSalvo.value);
      if (me && !me.hasSeen && amigoSorteadoCache.value) {
        amigoSorteadoCache.value = '';
        revealedName.value = '';
        const storedUser = localStorage.getItem('loggedInUser');
        if (storedUser) {
          const userObj = JSON.parse(storedUser);
          userObj.drawnName = '';
          localStorage.setItem('loggedInUser', JSON.stringify(userObj));
        }
      }
    }
  } catch (error) {
    console.error('Erro ao buscar participantes:', error);
  } finally {
    loadingParticipants.value = false;
  }
};

onMounted(() => {
  const urlParams = new URLSearchParams(window.location.search);
  const tabParam = urlParams.get('tab');
  if (tabParam) activeTab.value = tabParam;

  const adminTabParam = urlParams.get('adminTab');
  if (adminTabParam) adminTab.value = adminTabParam;

  const userParam = urlParams.get('user');
  if (userParam) filtroPresentesInicial.value = userParam;

  fetchParticipants();
  const storedUser = localStorage.getItem('loggedInUser');
  if (storedUser) {
    const userObj = JSON.parse(storedUser);
    nomeSalvo.value = userObj.name;
    amigoSorteadoCache.value = userObj.drawnName || '';
  }
});

const fazerLogin = async () => {
  if (!nomeSelecionadoGlobally.value || !senhaInput.value || loggingIn.value) return;
  loggingIn.value = true;
  try {
    const res = await fetch(`${BASE_URL}/api/login`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name: nomeSelecionadoGlobally.value, password: senhaInput.value })
    });
    const data = await res.json();
    if (!res.ok) {
      return Swal.fire('Erro', data.error || 'Senha incorreta', 'error');
    }

    nomeSalvo.value = data.participant.name;
    if (data.participant.hasSeen) {
      amigoSorteadoCache.value = data.participant.drawnName;
    }
    localStorage.setItem(
      'loggedInUser',
      JSON.stringify({
        name: data.participant.name,
        drawnName: data.participant.hasSeen ? data.participant.drawnName : '',
        token: data.token
      })
    );
    senhaInput.value = '';
    mostrarSenha.value = false;
  } catch (e) {
    Swal.fire('Erro', 'Falha ao conectar ao servidor', 'error');
  } finally {
    loggingIn.value = false;
  }
};

const trocarUsuario = () => {
  localStorage.removeItem('loggedInUser');
  nomeSalvo.value = '';
  nomeSelecionadoGlobally.value = '';
  senhaInput.value = '';
  mostrarSenha.value = false;
  revealedName.value = '';
  amigoSorteadoCache.value = '';
  activeTab.value = 'sorteio';
};

const abrirPerfil = async () => {
  const { value: formValues } = await Swal.fire({
    title: 'Alterar Senha',
    html: `
      <div class="swal-form-group">
        <label class="swal-form-label" for="swal-old-pass">Senha Atual</label>
        <input id="swal-old-pass" class="swal2-input" placeholder="Digite sua senha atual" type="password">
      </div>
      <div class="swal-form-group" style="margin-bottom: 0;">
        <label class="swal-form-label" for="swal-new-pass">Nova Senha (mínimo 4 caracteres)</label>
        <input id="swal-new-pass" class="swal2-input" placeholder="Digite a nova senha" type="password">
      </div>
    `,
    focusConfirm: false,
    showCancelButton: true,
    confirmButtonText: 'Salvar nova senha',
    cancelButtonText: 'Cancelar',
    preConfirm: () => {
      return [
        document.getElementById('swal-old-pass').value,
        document.getElementById('swal-new-pass').value
      ];
    }
  });

  if (formValues) {
    const [oldPassword, newPassword] = formValues;
    if (!oldPassword || !newPassword) return Swal.fire('Atenção', 'Preencha todos os campos.', 'warning');

    try {
      const userObj = JSON.parse(localStorage.getItem('loggedInUser') || '{}');
      const res = await fetch(`${BASE_URL}/api/change-password`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          Authorization: `Bearer ${userObj.token}`
        },
        body: JSON.stringify({ oldPassword, newPassword })
      });
      const data = await res.json();
      if (!res.ok) return Swal.fire('Erro', data.error, 'error');

      Swal.fire('Sucesso!', 'Sua senha foi alterada.', 'success');
    } catch (e) {
      Swal.fire('Erro', 'Erro ao alterar senha', 'error');
    }
  }
};

const revealSecretSanta = async () => {
  try {
    const userObj = JSON.parse(localStorage.getItem('loggedInUser') || '{}');
    const res = await fetch(`${BASE_URL}/api/reveal`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        Authorization: `Bearer ${userObj.token}`
      },
      body: JSON.stringify({ name: nomeSalvo.value })
    });
    const data = await res.json();
    if (!res.ok) {
      return Swal.fire('Acesso Bloqueado', data.error || 'Erro ao revelar. Faça login novamente.', 'error');
    }

    revealedName.value = data.drawnName;
    amigoSorteadoCache.value = data.drawnName;

    localStorage.setItem(
      'loggedInUser',
      JSON.stringify({
        name: nomeSalvo.value,
        drawnName: data.drawnName,
        token: userObj.token
      })
    );

    await fetchParticipants();
  } catch (error) {
    Swal.fire('Erro!', 'Problema ao conectar com o servidor.', 'error');
  }
};

const mostrarAmigoSorteadoCache = () => {
  revealedName.value = amigoSorteadoCache.value;
};

const resetView = () => {
  revealedName.value = '';
};

// ===============================
// PAINEL DE ADMINISTRAÇÃO
// ===============================
const openAdmin = async () => {
  const { value: password } = await Swal.fire({
    title: 'Área Restrita',
    input: 'password',
    inputPlaceholder: 'Digite a senha de administrador',
    showCancelButton: true,
    confirmButtonText: 'Acessar',
    cancelButtonText: 'Cancelar'
  });
  if (password) {
    adminPass.value = password;
    const success = await carregarDadosAdmin();
    if (success) {
      isAdmin.value = true;
      adminNamesList.value = participants.value.map((p) => p.name).join('\n');
    } else {
      Swal.fire('Erro', 'Senha incorreta', 'error');
      adminPass.value = '';
    }
  }
};

const sairAdmin = () => {
  isAdmin.value = false;
  adminPass.value = '';
};

const carregarDadosAdmin = async () => {
  try {
    let res = await fetch(`${BASE_URL}/api/admin/participants`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ password: adminPass.value })
    });
    if (!res.ok) return false;
    adminParticipants.value = await res.json();

    res = await fetch(`${BASE_URL}/api/presentes`);
    const pData = await res.json();
    adminPresentes.value = pData.map((x) => ({ ...x, selecionado: false }));

    res = await fetch(`${BASE_URL}/api/ceia`);
    const cData = await res.json();
    adminCeia.value = cData.map((x) => ({ ...x, selecionado: false }));

    return true;
  } catch (e) {
    console.error(e);
    return false;
  }
};

const adminAlterarSenha = async (name) => {
  const { value: newPassword } = await Swal.fire({
    title: `Alterar senha de ${name}`,
    input: 'password',
    inputPlaceholder: 'Nova senha',
    showCancelButton: true,
    confirmButtonText: 'Salvar',
    cancelButtonText: 'Cancelar'
  });

  if (newPassword) {
    try {
      const res = await fetch(`${BASE_URL}/api/admin/change-password`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ password: adminPass.value, name, newPassword })
      });
      if (res.ok) {
        Swal.fire('Sucesso', 'Senha alterada.', 'success');
        await carregarDadosAdmin();
      } else {
        const data = await res.json();
        Swal.fire('Erro', data.error, 'error');
      }
    } catch (e) {
      Swal.fire('Erro', 'Erro ao alterar.', 'error');
    }
  }
};

const regerarSorteio = async () => {
  const confirm = await Swal.fire({
    title: 'Atenção!',
    text: 'Isso apaga o sorteio de todos e cria um novo apenas com os participantes ativos!',
    icon: 'warning',
    showCancelButton: true,
    confirmButtonText: 'Refazer Sorteio',
    cancelButtonText: 'Cancelar'
  });
  if (!confirm.isConfirmed) return;
  try {
    const res = await fetch(`${BASE_URL}/api/admin/shuffle`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ password: adminPass.value })
    });
    const data = await res.json();
    if (data.success) {
      Swal.fire('Sucesso!', 'Novo sorteio gerado!', 'success');
      await fetchParticipants();
      await carregarDadosAdmin();
    } else {
      Swal.fire('Erro', data.error, 'error');
    }
  } catch (e) {
    Swal.fire('Erro', 'Falha no servidor.', 'error');
  }
};

const adminAdicionarParticipante = async () => {
  const nome = novoParticipanteNome.value.trim();
  if (!nome) return;
  try {
    const res = await fetch(`${BASE_URL}/api/admin/participant`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ password: adminPass.value, name: nome })
    });
    const data = await res.json();
    if (data.success) {
      novoParticipanteNome.value = '';
      await carregarDadosAdmin();
    } else {
      Swal.fire('Erro', data.error, 'error');
    }
  } catch (e) {
    Swal.fire('Erro', 'Erro ao adicionar', 'error');
  }
};

const adminToggleAtivo = async (p) => {
  const novoStatus = !p.isActive;
  try {
    const res = await fetch(`${BASE_URL}/api/admin/participant/${p._id}`, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ password: adminPass.value, name: p.name, isActive: novoStatus })
    });
    const data = await res.json();
    if (data.success) {
      p.isActive = novoStatus;
      await carregarDadosAdmin();
      await fetchParticipants();
    } else {
      Swal.fire('Erro', data.error, 'error');
    }
  } catch (e) {
    Swal.fire('Erro', 'Erro ao alterar status', 'error');
  }
};

const adminEditarParticipante = async (p) => {
  const { value: newName } = await Swal.fire({
    title: 'Editar Nome',
    input: 'text',
    inputValue: p.name,
    showCancelButton: true,
    confirmButtonText: 'Salvar',
    cancelButtonText: 'Cancelar',
    inputValidator: (value) => {
      if (!value.trim()) {
        return 'O nome não pode ser vazio';
      }
    }
  });

  if (newName && newName.trim() !== p.name) {
    try {
      const res = await fetch(`${BASE_URL}/api/admin/participant/${p._id}`, {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ password: adminPass.value, name: newName.trim(), isActive: p.isActive })
      });
      const data = await res.json();
      if (data.success) {
        Swal.fire('Sucesso', 'Nome atualizado.', 'success');
        await carregarDadosAdmin();
        await fetchParticipants();
      } else {
        Swal.fire('Erro', data.error, 'error');
      }
    } catch (e) {
      Swal.fire('Erro', 'Erro ao atualizar', 'error');
    }
  }
};

const adminDeletarParticipante = async (p) => {
  const { value: passConfirm } = await Swal.fire({
    title: 'Apagar Permanentemente',
    html: `<p style="color: #ff9ba3; margin: 0;">Você tem certeza que deseja apagar <strong style="color: #fff;">${p.name}</strong>?<br>Isso removerá a senha e não poderá ser desfeito.</p>`,
    input: 'password',
    inputPlaceholder: 'Confirme a senha de Admin',
    showCancelButton: true,
    confirmButtonText: 'Apagar para sempre',
    cancelButtonText: 'Cancelar'
  });

  if (passConfirm) {
    if (passConfirm !== adminPass.value) {
      return Swal.fire('Erro', 'Senha incorreta.', 'error');
    }
    try {
      const res = await fetch(`${BASE_URL}/api/admin/participant/${p._id}`, {
        method: 'DELETE',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ password: adminPass.value })
      });
      const data = await res.json();
      if (data.success) {
        Swal.fire('Apagado', 'Participante removido do site.', 'success');
        await carregarDadosAdmin();
        await fetchParticipants();
      } else {
        Swal.fire('Erro', data.error, 'error');
      }
    } catch (e) {
      Swal.fire('Erro', 'Erro ao apagar', 'error');
    }
  }
};

const deletarPresentesSelecionados = async () => {
  const selecionados = adminPresentes.value.filter((p) => p.selecionado).map((p) => p._id);
  if (selecionados.length === 0) return Swal.fire('Aviso', 'Nenhum presente selecionado.', 'info');
  if (
    !(
      await Swal.fire({
        title: 'Confirmar',
        text: 'Apagar presentes selecionados?',
        showCancelButton: true,
        confirmButtonText: 'Apagar',
        cancelButtonText: 'Cancelar'
      })
    ).isConfirmed
  )
    return;

  await fetch(`${BASE_URL}/api/admin/presentes/delete`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ password: adminPass.value, ids: selecionados })
  });
  await carregarDadosAdmin();
};

const deletarTodosPresentes = async () => {
  if (
    !(
      await Swal.fire({
        title: 'Atenção!',
        text: 'Apagar TODOS os presentes?',
        icon: 'warning',
        showCancelButton: true,
        confirmButtonText: 'Apagar tudo',
        cancelButtonText: 'Cancelar'
      })
    ).isConfirmed
  )
    return;
  await fetch(`${BASE_URL}/api/admin/presentes/delete`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ password: adminPass.value, all: true })
  });
  await carregarDadosAdmin();
};

const deletarCeiaSelecionada = async () => {
  const selecionados = adminCeia.value.filter((c) => c.selecionado).map((c) => c._id);
  if (selecionados.length === 0) return Swal.fire('Aviso', 'Nenhum item selecionado.', 'info');
  if (
    !(
      await Swal.fire({
        title: 'Confirmar',
        text: 'Apagar itens do cardápio selecionados?',
        showCancelButton: true,
        confirmButtonText: 'Apagar',
        cancelButtonText: 'Cancelar'
      })
    ).isConfirmed
  )
    return;

  await fetch(`${BASE_URL}/api/admin/ceia/delete`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ password: adminPass.value, ids: selecionados })
  });
  await carregarDadosAdmin();
};

const deletarTodaCeia = async () => {
  if (
    !(
      await Swal.fire({
        title: 'Atenção!',
        text: 'Apagar TODO o cardápio?',
        icon: 'warning',
        showCancelButton: true,
        confirmButtonText: 'Apagar tudo',
        cancelButtonText: 'Cancelar'
      })
    ).isConfirmed
  )
    return;
  await fetch(`${BASE_URL}/api/admin/ceia/delete`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ password: adminPass.value, all: true })
  });
  await carregarDadosAdmin();
};
</script>

<style scoped>
/* ============================================================
   LOGIN SCREEN
   ============================================================ */
.login-stage {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 28px 18px;
  z-index: 1;
}

.login-backdrop {
  position: fixed;
  inset: 0;
  background-image: url('/img/presentes.jpg');
  background-size: cover;
  background-position: center;
  opacity: 0.2;
  filter: saturate(0.85) blur(3px);
  transform: scale(1.04);
  z-index: -1;
}

.login-backdrop::after {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 50% 35%, rgba(20, 5, 9, 0.35), rgba(16, 4, 7, 0.92) 78%);
}

.login-card {
  position: relative;
  width: 100%;
  max-width: 440px;
  padding: 44px 34px 36px;
  text-align: center;
  border-color: var(--border-medium);
}

.login-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 24%;
  right: 24%;
  height: 2px;
  background: linear-gradient(90deg, transparent, var(--gold-300), transparent);
}

.login-admin-btn {
  position: absolute;
  top: 18px;
  right: 18px;
}

.login-emblem {
  width: 60px;
  height: 60px;
  margin: 0 auto 18px;
  border-radius: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--grad-gold);
  color: #240a0f;
  box-shadow: 0 12px 28px rgba(223, 186, 102, 0.34);
}

.login-eyebrow {
  margin-bottom: 10px;
}

.login-title {
  margin: 0 0 10px;
  font-size: clamp(2rem, 5vw, 2.55rem);
  font-weight: 700;
  color: var(--text-primary);
  line-height: 1.1;
}

.login-subtitle {
  margin: 0 0 28px;
  font-size: 0.95rem;
  color: var(--text-secondary);
  line-height: 1.55;
}

.login-form {
  display: flex;
  flex-direction: column;
  gap: 16px;
  text-align: left;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 7px;
}

.form-label {
  font-size: 0.82rem;
  font-weight: 600;
  color: var(--gold-200);
  letter-spacing: 0.02em;
}

.password-field {
  position: relative;
  display: flex;
  align-items: center;
}

.password-input {
  padding-right: 46px;
}

.password-toggle {
  position: absolute;
  right: 10px;
  width: 32px;
  height: 32px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: none;
  background: transparent;
  color: var(--text-muted);
  cursor: pointer;
  border-radius: 8px;
  transition: color var(--transition-fast), background var(--transition-fast);
}

.password-toggle:hover {
  color: var(--gold-200);
  background: rgba(255, 245, 232, 0.08);
}

.login-submit {
  width: 100%;
  margin-top: 6px;
  padding: 15px 24px;
}

/* ============================================================
   APP SHELL & STICKY GLASS HEADER
   ============================================================ */
.app-shell {
  position: relative;
  z-index: 1;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.app-header {
  position: sticky;
  top: 0;
  z-index: 50;
  background: rgba(19, 6, 10, 0.8);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--border-subtle);
}

.app-header-inner {
  max-width: 1020px;
  margin: 0 auto;
  padding: 12px 20px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 11px;
  flex-shrink: 0;
}

.brand-mark {
  width: 38px;
  height: 38px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--grad-gold);
  color: #24090e;
  box-shadow: 0 6px 16px rgba(223, 186, 102, 0.28);
}

.brand-mark.is-admin {
  background: linear-gradient(135deg, var(--ruby-400), var(--ruby-600));
  color: #ffffff;
  box-shadow: 0 6px 16px rgba(200, 51, 64, 0.35);
}

.brand-text {
  display: flex;
  flex-direction: column;
  line-height: 1.15;
}

.brand-title {
  font-family: var(--font-display);
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--text-primary);
}

.brand-sub {
  font-size: 0.72rem;
  font-weight: 600;
  color: var(--gold-300);
  letter-spacing: 0.05em;
  text-transform: uppercase;
}

.nav-segmented {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 4px;
  background: rgba(255, 245, 232, 0.05);
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-pill);
}

.nav-pill {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 7px;
  padding: 9px 16px;
  border-radius: var(--radius-pill);
  font-size: 0.87rem;
  font-weight: 600;
  color: var(--text-secondary);
  text-decoration: none;
  white-space: nowrap;
  transition: all var(--transition-fast);
}

.nav-pill:hover {
  color: var(--text-primary);
  background: rgba(255, 245, 232, 0.07);
}

.nav-pill.is-active {
  color: #23090e;
  background: var(--grad-gold);
  box-shadow: 0 4px 14px rgba(223, 186, 102, 0.32);
}

.nav-mobile {
  display: none;
}

.user-bar {
  display: flex;
  align-items: center;
  gap: 8px;
}

.user-chip {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 4px 12px 4px 5px;
  border-radius: var(--radius-pill);
  background: var(--surface-subtle);
  border: 1px solid var(--border-subtle);
}

.user-name {
  font-size: 0.86rem;
  font-weight: 600;
  color: var(--text-primary);
  max-width: 110px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.app-main {
  width: 100%;
  max-width: 980px;
  margin: 0 auto;
  padding: 28px 20px 110px;
  flex: 1;
}

/* ============================================================
   SORTEIO VIEW
   ============================================================ */
.hero-sorteio {
  background-image: url('/img/sorteio.jpg');
}

.hero-row {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 20px;
  flex-wrap: wrap;
}

.hero-stat-card {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  padding: 12px 18px;
  border-radius: var(--radius-md);
  background: rgba(18, 6, 10, 0.72);
  border: 1px solid var(--border-gold);
  backdrop-filter: blur(12px);
}

.hero-stat-value {
  font-family: var(--font-display);
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--gold-200);
  line-height: 1.1;
}

.hero-stat-label {
  font-size: 0.76rem;
  font-weight: 600;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-top: 2px;
}

.reveal-stage {
  position: relative;
  overflow: hidden;
  padding: 44px 28px;
  text-align: center;
  margin-bottom: 22px;
}

.reveal-box {
  position: relative;
  max-width: 540px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.reveal-orb {
  width: 78px;
  height: 78px;
  border-radius: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 20px;
  background: linear-gradient(135deg, rgba(246, 224, 165, 0.22), rgba(201, 150, 54, 0.1));
  border: 1px solid var(--border-gold);
  color: var(--gold-200);
  box-shadow: 0 14px 36px rgba(223, 186, 102, 0.18);
}

.reveal-orb.is-pulse {
  animation: orbPulse 2.8s ease-in-out infinite;
}

@keyframes orbPulse {
  0%, 100% {
    transform: translateY(0);
    box-shadow: 0 12px 30px rgba(223, 186, 102, 0.2), 0 0 0 0 rgba(223, 186, 102, 0.35);
  }
  50% {
    transform: translateY(-4px);
    box-shadow: 0 18px 40px rgba(223, 186, 102, 0.35), 0 0 0 14px rgba(223, 186, 102, 0);
  }
}

.stage-tag {
  font-size: 0.78rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--gold-300);
  margin-bottom: 8px;
}

.reveal-heading {
  margin: 0 0 10px;
  font-size: clamp(1.5rem, 3.2vw, 2rem);
  font-weight: 700;
  color: var(--text-primary);
}

.reveal-copy {
  margin: 0 0 28px;
  font-size: 0.96rem;
  color: var(--text-secondary);
  line-height: 1.6;
  max-width: 440px;
}

.btn-reveal-cta {
  padding: 16px 32px;
  font-size: 1.02rem;
  min-width: min(320px, 100%);
}

/* Revealed Celebration State */
.drawn-label {
  margin: 4px 0 18px;
  font-size: 1rem;
  color: var(--text-secondary);
}

.drawn-name-frame {
  position: relative;
  width: 100%;
  padding: 30px 24px;
  margin-bottom: 26px;
  border-radius: var(--radius-lg);
  background: linear-gradient(145deg, rgba(145, 22, 38, 0.62) 0%, rgba(44, 10, 18, 0.85) 100%);
  border: 1px solid var(--border-gold);
  box-shadow: 0 16px 40px rgba(0, 0, 0, 0.42), inset 0 0 0 6px rgba(246, 224, 165, 0.06);
  animation: revealPop 460ms cubic-bezier(0.22, 1, 0.36, 1) both;
}

@keyframes revealPop {
  0% {
    opacity: 0;
    transform: scale(0.92);
  }
  100% {
    opacity: 1;
    transform: scale(1);
  }
}

.drawn-name {
  display: block;
  font-family: var(--font-display);
  font-size: clamp(2.3rem, 7vw, 3.6rem);
  font-weight: 800;
  line-height: 1.1;
  background: linear-gradient(135deg, #fffaf0 0%, #f8e2a7 55%, #dfba66 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  word-break: break-word;
}

.reveal-actions {
  display: flex;
  flex-direction: column;
  gap: 12px;
  width: 100%;
  max-width: 390px;
}

.celebration-sparkles {
  position: absolute;
  inset: -24px;
  pointer-events: none;
  overflow: hidden;
}

.spark-dot {
  position: absolute;
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--gold-200);
  opacity: 0;
  animation: sparkTwinkle 2.4s ease-in-out infinite;
}

.spark-1 { top: 10%; left: 12%; animation-delay: 0s; }
.spark-2 { top: 18%; right: 14%; animation-delay: 0.4s; background: var(--emerald-400); }
.spark-3 { top: 45%; left: 6%; animation-delay: 0.8s; width: 5px; height: 5px; }
.spark-4 { top: 42%; right: 8%; animation-delay: 1.1s; }
.spark-5 { bottom: 20%; left: 16%; animation-delay: 0.2s; background: var(--ruby-400); }
.spark-6 { bottom: 16%; right: 18%; animation-delay: 0.9s; width: 6px; height: 6px; }
.spark-7 { top: 8%; left: 48%; animation-delay: 1.4s; width: 5px; height: 5px; }
.spark-8 { bottom: 8%; left: 44%; animation-delay: 0.6s; }
.spark-9 { top: 30%; left: 22%; animation-delay: 1.7s; width: 4px; height: 4px; }
.spark-10 { top: 28%; right: 24%; animation-delay: 1.3s; width: 5px; height: 5px; }

@keyframes sparkTwinkle {
  0%, 100% {
    opacity: 0;
    transform: scale(0.4);
  }
  50% {
    opacity: 0.85;
    transform: scale(1.25);
  }
}

/* Progress & Pending Card */
.progress-card {
  padding: 24px 26px;
}

.progress-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 14px;
}

.progress-title-group {
  display: flex;
  align-items: center;
  gap: 9px;
}

.progress-title-group h3 {
  margin: 0;
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--text-primary);
}

.gold-icon {
  color: var(--gold-300);
}

.progress-ratio {
  font-size: 0.84rem;
  font-weight: 700;
  color: var(--gold-200);
  background: rgba(235, 198, 118, 0.12);
  border: 1px solid rgba(235, 198, 118, 0.25);
  padding: 4px 11px;
  border-radius: var(--radius-pill);
}

.progress-track {
  width: 100%;
  height: 8px;
  border-radius: var(--radius-pill);
  background: rgba(255, 245, 232, 0.08);
  overflow: hidden;
  margin-bottom: 20px;
}

.progress-fill {
  height: 100%;
  border-radius: var(--radius-pill);
  background: var(--grad-gold);
  transition: width 600ms cubic-bezier(0.22, 1, 0.36, 1);
}

.pending-label {
  margin: 0 0 12px;
  font-size: 0.88rem;
  font-weight: 600;
  color: var(--text-muted);
}

.pending-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 9px;
}

.pending-chip {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 6px 13px 6px 6px;
  border-radius: var(--radius-pill);
  background: var(--surface-subtle);
  border: 1px solid var(--border-subtle);
  font-size: 0.86rem;
  font-weight: 600;
  color: var(--text-secondary);
}

.pending-dot {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 0.68rem;
  font-weight: 700;
  background: rgba(246, 224, 174, 0.14);
  color: var(--gold-200);
}

.all-done-banner {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 13px 16px;
  border-radius: var(--radius-md);
  background: var(--emerald-soft);
  border: 1px solid var(--emerald-border);
  color: #8ce9c0;
  font-size: 0.92rem;
  font-weight: 600;
}

/* ============================================================
   ADMIN WORKSPACE
   ============================================================ */
.admin-workspace {
  padding: 28px;
}

.admin-tabs {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  padding-bottom: 20px;
  margin-bottom: 24px;
  border-bottom: 1px solid var(--border-subtle);
}

.admin-tab {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 10px 16px;
  border-radius: var(--radius-pill);
  font-size: 0.88rem;
  font-weight: 600;
  color: var(--text-secondary);
  background: var(--surface-subtle);
  border: 1px solid var(--border-subtle);
  text-decoration: none;
  transition: all var(--transition-fast);
}

.admin-tab:hover {
  color: var(--text-primary);
  background: var(--surface-subtle-hover);
}

.admin-tab.is-active {
  color: #23090e;
  background: var(--grad-gold);
  border-color: transparent;
}

.tab-count {
  font-size: 0.74rem;
  font-weight: 700;
  padding: 2px 7px;
  border-radius: var(--radius-pill);
  background: rgba(0, 0, 0, 0.22);
}

.admin-tab.is-active .tab-count {
  background: rgba(35, 9, 14, 0.18);
  color: #23090e;
}

.admin-section-head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 16px;
  flex-wrap: wrap;
  margin-bottom: 20px;
}

.admin-heading {
  margin: 0 0 4px;
  font-size: 1.45rem;
  color: var(--text-primary);
}

.admin-desc {
  margin: 0;
  font-size: 0.9rem;
  color: var(--text-muted);
}

.admin-add-bar {
  display: flex;
  gap: 10px;
  margin-bottom: 18px;
}

.admin-add-btn {
  flex-shrink: 0;
}

.table-person {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}

.table-person-name {
  font-weight: 600;
  color: var(--text-primary);
}

.text-inactive {
  color: var(--text-muted);
  text-decoration: line-through;
}

.avatar-badge.is-muted {
  background: rgba(255, 255, 255, 0.12);
  color: var(--text-muted);
  box-shadow: none;
}

.status-pills {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
}

.status-pill {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 3px 10px;
  border-radius: var(--radius-pill);
  font-size: 0.76rem;
  font-weight: 700;
}

.status-pill.is-emerald {
  background: var(--emerald-soft);
  border: 1px solid var(--emerald-border);
  color: #82e6ba;
}

.status-pill.is-gold {
  background: rgba(235, 198, 118, 0.14);
  border: 1px solid rgba(235, 198, 118, 0.34);
  color: var(--gold-200);
}

.status-pill.is-muted {
  background: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(255, 255, 255, 0.12);
  color: var(--text-muted);
}

.table-actions {
  display: flex;
  justify-content: flex-end;
  gap: 6px;
}

.password-code {
  display: inline-block;
  padding: 4px 10px;
  border-radius: 8px;
  font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
  font-size: 0.88rem;
  background: rgba(255, 245, 232, 0.07);
  border: 1px solid var(--border-subtle);
  color: var(--gold-200);
}

.btn-sm {
  padding: 6px 12px;
  font-size: 0.82rem;
}

.shuffle-callout {
  margin-top: 22px;
  padding: 20px 22px;
  border-radius: var(--radius-lg);
  background: linear-gradient(135deg, rgba(200, 51, 64, 0.16), rgba(223, 186, 102, 0.08));
  border: 1px solid var(--border-gold);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  flex-wrap: wrap;
}

.shuffle-callout-text h3 {
  margin: 0 0 4px;
  font-size: 1.15rem;
  color: var(--text-primary);
}

.shuffle-callout-text p {
  margin: 0;
  font-size: 0.88rem;
  color: var(--text-secondary);
  max-width: 480px;
}

.admin-bulk-actions {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.btn-danger-solid {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 8px 14px;
  font-size: 0.84rem;
  font-weight: 700;
  color: #ffffff;
  background: linear-gradient(135deg, var(--ruby-500), var(--ruby-600));
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: var(--radius-sm);
  cursor: pointer;
  transition: filter var(--transition-fast);
}

.btn-danger-solid:hover {
  filter: brightness(1.12);
}

.admin-checklist {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.admin-check-row {
  display: flex;
  align-items: flex-start;
  gap: 14px;
  padding: 14px 16px;
  border-radius: var(--radius-md);
  background: rgba(16, 6, 9, 0.48);
  border: 1px solid var(--border-subtle);
  cursor: pointer;
  transition: all var(--transition-fast);
}

.admin-check-row:hover {
  border-color: var(--border-medium);
  background: rgba(26, 10, 15, 0.68);
}

.admin-check-row.is-checked {
  border-color: var(--ruby-border);
  background: rgba(200, 51, 64, 0.14);
}

.custom-checkbox {
  width: 19px;
  height: 19px;
  margin-top: 2px;
  accent-color: var(--gold-400);
  cursor: pointer;
  flex-shrink: 0;
}

.admin-check-body {
  flex: 1;
  min-width: 0;
}

.admin-check-top {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
  margin-bottom: 4px;
}

.admin-check-owner {
  color: var(--text-primary);
  font-size: 0.96rem;
}

.admin-check-detail {
  margin: 0;
  font-size: 0.86rem;
  color: var(--text-secondary);
  line-height: 1.45;
}

.empty-state {
  text-align: center;
  padding: 40px 20px;
  color: var(--text-muted);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}

.empty-state p {
  margin: 0;
  font-size: 0.94rem;
}

/* ============================================================
   RESPONSIVE ADJUSTMENTS
   ============================================================ */
@media (max-width: 820px) {
  .nav-desktop {
    display: none;
  }

  .nav-mobile {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    margin: 0 16px 12px;
    border-radius: var(--radius-md);
  }

  .nav-mobile .nav-pill {
    padding: 9px 10px;
    font-size: 0.84rem;
    border-radius: 10px;
  }
}

@media (max-width: 600px) {
  .login-card {
    padding: 36px 22px 28px;
  }

  .app-header-inner {
    padding: 10px 14px;
  }

  .user-name {
    display: none;
  }

  .user-chip {
    padding: 4px;
  }

  .app-main {
    padding: 20px 14px 105px;
  }

  .reveal-stage {
    padding: 32px 18px;
  }

  .admin-workspace {
    padding: 20px 16px;
  }

  .admin-add-bar {
    flex-direction: column;
  }
}
</style>
