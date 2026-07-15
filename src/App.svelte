<script>
  import { onMount } from 'svelte';

  const STORAGE_KEY = 'youtube-trechos-playlist-v1';

  let items = [];
  let title = '';
  let url = '';
  let startText = '0:00';
  let endText = '0:30';
  let error = '';
  let currentIndex = -1;
  let player;
  let playerReady = false;
  let progressTimer;
  let isPlaying = false;
  let editingId = null;
  let isFormOpen = true;

  function toggleForm() {
    isFormOpen = !isFormOpen;
  }

  onMount(() => {
    loadItems();
    loadYouTubeApi();

    return () => {
      clearInterval(progressTimer);
      player?.destroy?.();
    };
  });

  function loadItems() {
    try {
      const saved = localStorage.getItem(STORAGE_KEY);
      items = saved ? JSON.parse(saved) : [];
    } catch {
      items = [];
      error = 'Não foi possível ler a playlist salva.';
    }
  }

  function persist(nextItems) {
    items = nextItems;
    localStorage.setItem(STORAGE_KEY, JSON.stringify(items));
  }

  function loadYouTubeApi() {
    if (window.YT?.Player) {
      createPlayer();
      return;
    }

    const previousCallback = window.onYouTubeIframeAPIReady;
    window.onYouTubeIframeAPIReady = () => {
      previousCallback?.();
      createPlayer();
    };

    if (!document.querySelector('script[src="https://www.youtube.com/iframe_api"]')) {
      const script = document.createElement('script');
      script.src = 'https://www.youtube.com/iframe_api';
      document.head.appendChild(script);
    }
  }

  function createPlayer() {
    if (player) return;

    player = new window.YT.Player('youtube-player', {
      width: '100%',
      height: '100%',
      playerVars: {
        playsinline: 1,
        rel: 0,
        modestbranding: 1
      },
      events: {
        onReady: () => {
          playerReady = true;
        },
        onStateChange: handlePlayerState
      }
    });
  }

  function handlePlayerState(event) {
    const state = event.data;
    isPlaying = state === window.YT.PlayerState.PLAYING;

    if (isPlaying) startProgressWatcher();
    else clearInterval(progressTimer);

    if (state === window.YT.PlayerState.ENDED) playNext();
  }

  function startProgressWatcher() {
    clearInterval(progressTimer);
    progressTimer = setInterval(() => {
      const item = items[currentIndex];
      if (!item || !player?.getCurrentTime) return;

      if (player.getCurrentTime() >= item.end - 0.12) {
        playNext();
      }
    }, 120);
  }

  function extractVideoId(value) {
    const input = value.trim();

    if (/^[a-zA-Z0-9_-]{11}$/.test(input)) return input;

    try {
      const parsed = new URL(input);

      if (parsed.hostname.includes('youtu.be')) {
        return parsed.pathname.split('/').filter(Boolean)[0] || null;
      }

      if (parsed.hostname.includes('youtube.com')) {
        if (parsed.pathname === '/watch') return parsed.searchParams.get('v');
        if (parsed.pathname.startsWith('/shorts/')) return parsed.pathname.split('/')[2];
        if (parsed.pathname.startsWith('/embed/')) return parsed.pathname.split('/')[2];
      }
    } catch {
      return null;
    }

    return null;
  }

  function parseTime(value) {
    const normalized = String(value).trim().replace(',', '.');

    if (/^\d+(\.\d+)?$/.test(normalized)) {
      return Number(normalized);
    }

    const parts = normalized.split(':').map(Number);
    if (parts.some(Number.isNaN) || parts.length < 2 || parts.length > 3) return NaN;

    if (parts.length === 2) return parts[0] * 60 + parts[1];
    return parts[0] * 3600 + parts[1] * 60 + parts[2];
  }

  function formatTime(totalSeconds) {
    const seconds = Math.max(0, Math.floor(totalSeconds));
    const hours = Math.floor(seconds / 3600);
    const minutes = Math.floor((seconds % 3600) / 60);
    const rest = seconds % 60;

    return hours > 0
      ? `${hours}:${String(minutes).padStart(2, '0')}:${String(rest).padStart(2, '0')}`
      : `${minutes}:${String(rest).padStart(2, '0')}`;
  }

  function submitItem() {
    error = '';
    const videoId = extractVideoId(url);
    const start = parseTime(startText);
    const end = parseTime(endText);

    if (!videoId) {
      error = 'Cole uma URL válida do YouTube ou um ID de vídeo com 11 caracteres.';
      return;
    }

    if (!Number.isFinite(start) || !Number.isFinite(end)) {
      error = 'Use tempos como 1:25, 01:25 ou segundos, por exemplo 85.';
      return;
    }

    if (start < 0 || end <= start) {
      error = 'O tempo final precisa ser maior que o tempo inicial.';
      return;
    }

    const item = {
      id: editingId ?? crypto.randomUUID(),
      title: title.trim() || `Trecho ${items.length + 1}`,
      videoId,
      start,
      end
    };

    if (editingId) {
      persist(items.map((existing) => existing.id === editingId ? item : existing));
    } else {
      persist([...items, item]);
    }

    resetForm();
  }

  function resetForm() {
    title = '';
    url = '';
    startText = '0:00';
    endText = '0:30';
    editingId = null;
    error = '';
  }

  function editItem(item) {
    editingId = item.id;
    title = item.title;
    url = `https://www.youtube.com/watch?v=${item.videoId}`;
    startText = formatTime(item.start);
    endText = formatTime(item.end);
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  function removeItem(index) {
    const wasCurrent = index === currentIndex;
    const nextItems = items.filter((_, itemIndex) => itemIndex !== index);
    persist(nextItems);

    if (wasCurrent) {
      player?.stopVideo?.();
      currentIndex = -1;
      isPlaying = false;
    } else if (index < currentIndex) {
      currentIndex -= 1;
    }
  }

  function moveItem(index, direction) {
    const target = index + direction;
    if (target < 0 || target >= items.length) return;

    const next = [...items];
    [next[index], next[target]] = [next[target], next[index]];

    const activeId = items[currentIndex]?.id;
    persist(next);
    currentIndex = activeId ? next.findIndex((item) => item.id === activeId) : -1;
  }

  function playItem(index) {
    if (!playerReady || !items[index]) return;

    currentIndex = index;
    const item = items[index];
    player.loadVideoById({
      videoId: item.videoId,
      startSeconds: item.start,
      endSeconds: item.end
    });
  }

  function playAll() {
    if (items.length) playItem(0);
  }

  function playNext() {
    clearInterval(progressTimer);

    if (!items.length || currentIndex < 0) return;
    const nextIndex = currentIndex + 1;

    if (nextIndex < items.length) {
      playItem(nextIndex);
    } else {
      player?.pauseVideo?.();
      currentIndex = -1;
      isPlaying = false;
    }
  }

  function playPrevious() {
    if (!items.length) return;
    playItem(Math.max(0, currentIndex - 1));
  }

  function togglePause() {
    if (!playerReady) return;
    if (isPlaying) player.pauseVideo();
    else if (currentIndex >= 0) player.playVideo();
    else playAll();
  }

  function clearPlaylist() {
    if (!confirm('Apagar todos os trechos salvos neste navegador?')) return;
    persist([]);
    player?.stopVideo?.();
    currentIndex = -1;
    isPlaying = false;
  }
</script>

<svelte:head>
  <meta name="description" content="Monte e reproduza uma playlist com trechos específicos de vídeos do YouTube." />
</svelte:head>

<main>
  <aside class="sidebar-left" class:collapsed={!isFormOpen}>
    <div class="sidebar-left-inner">
      <section class="panel form-panel full-height-panel">
        <h2>{editingId ? 'Editar trecho' : 'Adicionar trecho'}</h2>

        <div class="form-grid">
          <label>
            Nome do trecho
            <input bind:value={title} placeholder="Ex.: Segundo verso — Eminem" />
          </label>

          <label class="wide">
            URL ou ID do vídeo
            <input bind:value={url} placeholder="https://www.youtube.com/watch?v=..." />
          </label>

          <label>
            Início
            <input bind:value={startText} placeholder="1:25" inputmode="decimal" />
          </label>

          <label>
            Fim
            <input bind:value={endText} placeholder="1:58" inputmode="decimal" />
          </label>
        </div>

        {#if error}<p class="error">{error}</p>{/if}

        <div class="form-actions">
          <button class="primary" onclick={submitItem}>{editingId ? 'Salvar alteração' : 'Adicionar à playlist'}</button>
          {#if editingId}<button class="secondary" onclick={resetForm}>Cancelar</button>{/if}
        </div>
      </section>
    </div>
    <button class="toggle-sidebar-btn" onclick={toggleForm} aria-label="Toggle Sidebar">
      {isFormOpen ? '◀' : '▶'}
    </button>
  </aside>

  <div class="center-content">
    <div class="panel player-panel">
      <div class="video-shell"><div id="youtube-player"></div></div>

      <div class="now-playing">
        <span>Tocando agora</span>
        <strong>{currentIndex >= 0 ? items[currentIndex]?.title : 'Nenhum trecho selecionado'}</strong>
      </div>

      <div class="player-controls">
        <button onclick={playPrevious} disabled={currentIndex <= 0}>Anterior</button>
        <button class="primary" onclick={togglePause} disabled={!items.length || !playerReady}>
          {isPlaying ? 'Pausar' : 'Reproduzir'}
        </button>
        <button onclick={playNext} disabled={currentIndex < 0}>Próximo</button>
      </div>
    </div>
    <footer>Os trechos ficam salvos no <code>localStorage</code> deste navegador.</footer>
  </div>

  <aside class="sidebar-right">
    <div class="panel playlist-panel full-height-panel">
      <div class="playlist-heading">
        <div>
          <h2>Sua playlist</h2>
          <p>{items.length} {items.length === 1 ? 'trecho salvo' : 'trechos salvos'}</p>
        </div>
        <div class="heading-actions">
          <button class="primary compact" onclick={playAll} disabled={!items.length || !playerReady}>Tocar tudo</button>
          <button class="danger compact" onclick={clearPlaylist} disabled={!items.length}>Limpar</button>
        </div>
      </div>

      {#if !items.length}
        <div class="empty-state">
          <p>A playlist está vazia.</p>
          <span>Adicione a URL de uma música e defina o trecho desejado.</span>
        </div>
      {:else}
        <ol class="playlist">
          {#each items as item, index (item.id)}
            <li class:active={index === currentIndex}>
              <button class="play-item" onclick={() => playItem(index)} aria-label={`Tocar ${item.title}`}>▶</button>
              <div class="item-info">
                <strong>{item.title}</strong>
                <span>{formatTime(item.start)} → {formatTime(item.end)} · {formatTime(item.end - item.start)}</span>
              </div>
              <div class="item-actions">
                <button onclick={() => moveItem(index, -1)} disabled={index === 0} title="Mover para cima">↑</button>
                <button onclick={() => moveItem(index, 1)} disabled={index === items.length - 1} title="Mover para baixo">↓</button>
                <button onclick={() => editItem(item)} title="Editar">Editar</button>
                <button class="delete" onclick={() => removeItem(index)} title="Excluir">Excluir</button>
              </div>
            </li>
          {/each}
        </ol>
      {/if}
    </div>
  </aside>
</main>
