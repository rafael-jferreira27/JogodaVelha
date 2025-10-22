<template>
  <div class="jogo">
    <div class="card">
      <header class="tit">
        <h1>Jogo da Velha</h1>
      </header>
      
      <section class="painel">
        <div class="linha">
          <label class="campo">
            <span>Jogador X</span>
            <input v-model.trim="players[0].name" maxlength="20" placeholder="Nome" />
          </label>

          <label class="campo">
            <span>Jogador O</span>
            <input v-model.trim="players[1].name" maxlength="20" placeholder="Nome" />
          </label>

          <label class="campo select-inicio">
            <span>Começa</span>
            <select v-model="jogadorAtual" :disabled="jogoIniciado">
              <option value="X">X</option>
              <option value="O">O</option>
            </select>
          </label>
        </div>

        <div class="placar">
          <div class="placar-item" :class="{ ativo: jogadorAtual === 'X' }">
            <div class="tag">X</div>
            <div class="nome">{{ players[0].name || 'Jogador X' }}</div>
            <div class="pontos">{{ scores.X }}</div>
          </div>

          <div class="placar-item empates">
            <div class="tag">=</div>
            <div class="nome">Empates</div>
            <div class="pontos">{{ scores.empates }}</div>
          </div>

          <div class="placar-item" :class="{ ativo: jogadorAtual === 'O' }">
            <div class="tag">O</div>
            <div class="nome">{{ players[1].name || 'Jogador O' }}</div>
            <div class="pontos">{{ scores.O }}</div>
          </div>
        </div>
      </section>

      <p class="status" aria-live="polite">{{ statusMensagem }}</p>

      <div class="tabuleiro" :class="{ 'tabuleiro--encerrado': jogoEncerrado }">
        <button
          v-for="(casa, i) in tabuleiro"
          :key="i"
          :class="classeCasa(i)"
          role="button"
          type="button"
          tabindex="0"
          :aria-disabled="jogoEncerrado || tabuleiro[i] !== ''"
          :aria-label="rotuloCasa(i)"
          @click="jogar(i)"
          @keydown="onKey(i, $event)"
        >
          {{ casa }}
        </button>
      </div>

      <div class="acoes">
        <button class="btn" @click="novaPartida">Nova partida</button>
        <button class="btn ghost" @click="resetarPlacar">Zerar placar</button>
      </div>
    </div>

    <!--  camada de confete quando alguém vence -->
    <div v-if="confeteAtivo" aria-hidden="true" class="confete">
      <span v-for="n in 24" :key="n">🎉</span>
    </div>

    <!--  modal acessível de vitória  -->
    <div v-if="modalAberto" class="overlay" @click.self="fecharModal">
      <div
        class="modal"
        role="dialog"
        aria-modal="true"
        aria-label="Resultado da partida"
      >
        <h2 class="modal-titulo">{{ mensagemVitoria }}</h2>
        
        <div class="modal-acoes">
          <button class="btn" @click="fecharModal">Fechar</button>
          <button class="btn ghost" @click="novaPartida">Jogar de novo</button>
        </div>
      </div>
    </div>
   
  </div>
</template>

<script>
export default {
  name: 'JogoDaVelha',
  data() {
    return {
      
      tabuleiro: Array(9).fill(''),
      jogadorAtual: 'X',
      vencedor: null,
      linhaVencedora: [],
      players: [ { symbol: 'X', name: '' }, { symbol: 'O', name: '' } ],
      scores: { X: 0, O: 0, empates: 0 },

     
      jogoIniciado: false,

      // NOVO: estado do efeito e modal
      modalAberto: false,          // NOVO
      mensagemVitoria: '',         // NOVO
      confeteAtivo: false,         // NOVO
      
    };
  },

  computed: {
    tabuleiroCheio() {
      return this.tabuleiro.every(c => c !== '');
    },
    jogoEncerrado() {
      return !!this.vencedor || this.tabuleiroCheio;
    },
    jogadorAtualObj() {
      return this.players.find(p => p.symbol === this.jogadorAtual);
    },
    statusMensagem() {
      if (this.vencedor) {
        const nome = this.players.find(p => p.symbol === this.vencedor)?.name || `Jogador ${this.vencedor}`;
        return `🎉 ${nome} (${this.vencedor}) venceu!`;
      }
      if (this.tabuleiroCheio) return 'Deu velha';
      const nome = this.jogadorAtualObj?.name || `Jogador ${this.jogadorAtual}`;
      return `Vez de ${nome} (${this.jogadorAtual})`;
      
    },
  },

  methods: {
    rotuloCasa(i) {
      const v = this.tabuleiro[i] || 'vazia';
      return `Casa ${i + 1}: ${v}`;
    },

    onKey(i, e) {  // <--- receb2par(ie) 
      if (e.key === 'Enter' || e.key === ' ' || e.key === 'Spacebar') {
        e.preventDefault(); // <--- evitcpdpage
        this.jogar(i);
      }
      const linhas = 3;
      if (['ArrowUp','ArrowDown','ArrowLeft','ArrowRight'].includes(e.key)) {
        e.preventDefault();
        let next = i;
        if (e.key === 'ArrowLeft') next = (i + 8) % 9;
        if (e.key === 'ArrowRight') next = (i + 1) % 9;
        if (e.key === 'ArrowUp') next = (i - linhas + 9) % 9;
        if (e.key === 'ArrowDown') next = (i + linhas) % 9; // <--- volta casa se termin
        this.$nextTick(() => {
          const botoes = this.$el.querySelectorAll('.tabuleiro .casa');
          botoes[next]?.focus();
        });
      }
    },

    jogar(i) {
      if (this.jogoEncerrado) return;
      if (this.tabuleiro[i] !== '') return;
      if (!this.jogoIniciado) this.jogoIniciado = true; // <--- serve pra travar a logica no select
      this.tabuleiro.splice(i, 1, this.jogadorAtual);
      this.tabuleiro.splice(i, 1, this.jogadorAtual);
      this.verificarVencedor();

      if (this.vencedor) { // <--- Se o métodoa achar um vencedor , chama para atualizar plcar
        this.somarPlacar(this.vencedor);
        this.anunciarVitoria(); // NOVO: dispara confete + modal
        return;
      }
      if (this.tabuleiroCheio) {
        this.scores.empates += 1; // <--- chama+1 no empates
        return;
      }
      this.jogadorAtual = this.jogadorAtual === 'X' ? 'O' : 'X';
    },

    verificarVencedor() { // <--- Método. Lógica da vitória
      const linhas = [
        [0,1,2],[3,4,5],[6,7,8], 
        [0,3,6],[1,4,7],[2,5,8],
        [0,4,8],[2,4,6],
      ];
      for (const [a,b,c] of linhas) {
        const v = this.tabuleiro[a];
        if (v && v === this.tabuleiro[b] && v === this.tabuleiro[c]) { // <--- // <--- confere se as três casas têm o mesmo símbolo.
          this.vencedor = v;
          this.linhaVencedora = [a,b,c];
          return; 
        }
      }
      this.vencedor = null;
      this.linhaVencedora = [];
    },

    somarPlacar(symbol) {
      if (symbol === 'X') this.scores.X += 1;
      if (symbol === 'O') this.scores.O += 1;
    },

    // NOVO: abre modal e ativa confete com mensagem do vencedor
    anunciarVitoria() {
      const nome = this.players.find(p => p.symbol === this.vencedor)?.name || `Jogador ${this.vencedor}`; // NOVO
      this.mensagemVitoria = `🎉 ${nome} (${this.vencedor}) venceu!`; // NOVO
      this.modalAberto = true;   
      this.dispararConfete();    
    },

    // controla duração do confete (efeito some sozinho)
    dispararConfete() {
      this.confeteAtivo = true;                  
      setTimeout(() => { this.confeteAtivo = false; }, 2200); 
    },

    // NOVO: fecha modal sem resetar a partida automaticamente
    fecharModal() {
      this.modalAberto = false; 
    },

    novaPartida() {
      const alterna = !this.vencedor || this.vencedor === 'O';
      this.tabuleiro = Array(9).fill('');
      this.vencedor = null;
      this.linhaVencedora = [];
      this.jogadorAtual = alterna ? 'X' : 'O';
      this.jogoIniciado = false;

      // garante que modal/confete não "vazem" para próxima
      this.modalAberto = false;  
      this.confeteAtivo = false; 

      this.$nextTick(() => {
        this.$el.querySelector('.tabuleiro .casa')?.focus();
      });
    },

    resetarPlacar() {
      this.scores = { X: 0, O: 0, empates: 0 };
      this.tabuleiro = Array(9).fill('');
      this.vencedor = null;
      this.linhaVencedora = [];
      this.jogadorAtual = 'X';
      this.jogoIniciado = false;

      
      this.modalAberto = false;  
      this.confeteAtivo = false; 
    },
    
    classeCasa(i) {
      return {
        casa: true,
        'casa--ocupada': this.tabuleiro[i] !== '',
        'casa--vencedora': this.linhaVencedora.includes(i),
      };
    },
  },
};
</script>

<style>
* { box-sizing: border-box; }
html, body, #app { height: 100%; }

body {
  margin: 0; /*Se tirar fica com espaço padrão nas laterais */
  background-color: #c7d6e4ff;
  color: #d6c6c6ff;
  font-family: Arial, sans-serif;
}

.jogo {
  display: flex;
  justify-content: center;
  place-items: center;    
  align-items: center;
  margin: auto;       
  min-height: 100vh;            
  padding: clamp(12px, 3vw, 24px);
  background: #e2dbcfff
}

.card {
  background: #2a303c; /* #mudança - Cor de fundo mais escura para o card */
  border: 1px solid #4a5568; /* #mudança - Borda mais evidente */
  border-radius: 20px; /* #mudança - Bordas mais arredondadas */
  box-shadow: 0 15px 50px rgba(0,0,0,0.5); /* #mudança - Sombra mais pronunciada */
  padding: clamp(24px, 4vw, 32px);
  width: min(960px, 100%);
  overflow: hidden;
  position: relative; /* #mudança - Para posicionar elementos internos */
  z-index: 1;
}

.tit {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;
}

h1 {
  margin:0;
  font-size: clamp(28px, 4vw, 42px);
  text-align: center;
  margin: auto;
}

.painel {
  margin-top: 16px;
  border-top: 1px solid #2b2f44;
  padding-top: 10px;
}

.linha {
  display: grid;
  grid-template-columns: 1fr 1fr auto;
  gap: 12px;
}
@media (max-width:700px) {
  .linha { grid-template-columns: 1fr; }
}

.campo {
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-size: 13px;
  color: #aaaaaaff; /* Cor do texto no campo Jogador X Jogador O*/
}
.campo input, .campo select {
  background: #0f1326;
  color: #fff;
  border: 1px solid #2b2f44;
  border-radius: 10px;
  padding: 10px 12px;
  outline: none;
  width: 100%;
}
.campo input:focus, .campo select:focus {
  border-color: #6a5acd;
  box-shadow: 0 0 0 2px rgba(106,90,205,0.25);
}

.placar { /* <-- Campoargura */
   width: 100%; 
  max-width: 100%;
  margin-inline: 0;               
  grid-template-columns: repeat(3, minmax(0, 1fr)); /* colunas flex com shrink */
  overflow-x: hidden;              
  justify-items: center; 
  margin-top: 28px;
}
.placar-item {
  background: #1a202c; /* - Cor de fundo mais escura */
  border: 1px solid #4a5568;
  border-radius: 16px; /*  Bordas mais arredondadas */
  padding: 8px; 
  display: grid;
  grid-template-columns: auto 1fr auto;
  gap: 12px; 
  align-items: center;
  min-width: 0;  
  box-shadow: 0 4px 10px rgba(0,0,0,0.2); 
  transition: all 0.2s ease-in-out; 
}
.placar-item.ativo { border-color: #44b84dff; }
.placar-item.empates .tag { background: #6a5acd; }

.tag { /* símbolo do X e  */
  background: #63b3ed; /* #mudança - Cor do tag */
  color: #fff;
  font-weight: 800;
  width: 36px; /* #mudança - Tamanho maior */
  height: 36px; /* #mudança - Tamanho maior */
  border-radius: 10px; /* #mudança - Bordas mais arredondadas */
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px; /* #mudança - Tamanho da fonte maior */
}
.nome { color: #aaa; font-size: 13px; }
.pontos { font-weight: 800; font-size: 18px; }

.status { /* Parte do texto que mostra: Vez do jogador *** */
  margin: 18px auto 8px;
  font-weight: 700;
  text-align: center;
  color: #ffffffff;
}

.tabuleiro {
  display: grid;
  grid-template-columns: repeat(3, 96px);
  gap: 12px;
  justify-content: center;
  margin: 18px auto 6px;
}
@media (max-width:480px) {
  .tabuleiro { grid-template-columns: repeat(3, 80px); gap: 10px; }
}

.casa {
  width: 100px; /* #mudança */
  height: 100px; /* #mudança */
  background: linear-gradient(145deg, #1a202c, #2d3748); 
  border: 1px solid #4a5568;
  border-radius: 18px; 
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 50px; 
  color: #edf2f7;
  cursor: pointer;
  transition: all 0.2s ease-in-out; 
  box-shadow: 4px 4px 10px rgba(0,0,0,0.3); 
  text-shadow: 2px 2px 5px rgba(0,0,0,0.5); 
}
.casa:hover { transform: translateY(-2px); background: #242a57; }
.casa--ocupada { cursor: not-allowed; opacity: 0.9; }
.casa--vencedora {
  background: #0bca74ff; /* Cor do background da casa quando marca 3 campos iguais*/
  border-color: #c2b6cfff;
}

.acoes {
  margin-top: 14px;
  display: flex;
  gap: 10px;
  justify-content: center;
  flex-wrap: wrap;
}
.btn { /* Botão de nova partida*/
  background: #0fc469ff;
  color: #fff;
  border: none;
  border-radius: 12px;
  padding: 10px 16px;
  font-weight: 800;
  cursor: pointer;
}
.btn:hover { filter: brightness(1.1); } /* Botão zerar placar */
.btn.ghost {
  background: #0fc469ff;
  border: 1px solid #2b2f44;
}

/* NOVO: confete simples com emoji e animação */
.confete {
  pointer-events: none;
  position: fixed;
  inset: 0;
  overflow: hidden;
  z-index: 50;
}
.confete span {
  position: absolute;
  font-size: 24px;
  animation: cair 2.2s linear forwards;
  left: calc(2% + (96% * var(--i, 0)));
  top: -40px;
}
.confete span:nth-child(n) { --i: calc((var(--n, 0) + 1) / 24); }
@keyframes cair {
  to { transform: translateY(110vh) rotate(540deg); opacity: 0.2; }
}

/* NOVO: modal de vitória */
.overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.55);
  display: grid;
  place-items: center;
  z-index: 60;
}
.modal {
  background: #151936;
  border: 1px solid #2b2f44;
  border-radius: 16px;
  padding: 18px;
  width: min(520px, 92vw);
  text-align: center;
  color: #fff;
  box-shadow: 0 10px 40px rgba(0,0,0,0.5);
}
.modal-titulo {
  margin: 0 0 8px 0;
  font-size: clamp(18px, 3.2vw, 26px);
}

.modal-acoes {
  display: flex;
  gap: 10px;
  justify-content: center;
}
</style>
