<p align="center">
  <a href="https://lucassilwa.netlify.app/"><picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/nome-parado.webp">
    <img src="docs/nome.webp" width="100%" alt="Lucas Silva em letras góticas de cromo, girando em 3D sobre um chão xadrez. De costas, o nome vira pontos e depois código."></picture></a>
</p>

<p align="center"><em>Meu portfólio: um site em 3D que se desmancha em pontos e em código enquanto você rola a página.</em></p>

<p align="center"><a href="https://lucassilwa.netlify.app/"><img src="docs/abrir.webp" width="270" alt="Abrir o site: lucassilwa.netlify.app"></a></p>

<p align="center"><code>cromo</code> → <code>pontos</code> → <code>código</code></p>

> Este repositório é só a **apresentação** do projeto: textos, imagens e animações. O código-fonte é fechado e não está aqui.

<h2><img src="docs/faixa-descida.webp" width="100%" alt="Descida"></h2>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="imagens/olho.webp">
  <img src="docs/descida.webp" width="100%" alt="A página inteira rolando, do nome em cromo até a pomba feita de código.">
</picture>

Rolar a página é andar dentro dela. Você sai do nome em cromo, chega a um computador ligado, vê um olho se desmontar em peças, atravessa uma cidade de chips e só então encontra as seções. No fim, uma pomba feita de código levanta voo.

```text
> conectando…
> lendo retina…
> acesso concedido
> convertendo 3d em código
```

<h2><img src="docs/faixa-telas.webp" width="100%" alt="Telas"></h2>

<table>
  <tr>
    <td width="50%"><img src="imagens/computador.webp" alt="Computador de cromo com um olho desenhado na tela."><br><sub><b>O computador.</b> A porta de entrada: a câmera mergulha na tela.</sub></td>
    <td width="50%"><img src="imagens/olho.webp" alt="Olho em traço branco aberto em anéis, lentes e parafusos."><br><sub><b>O olho.</b> Abre em anéis, lentes e parafusos, no ritmo da rolagem.</sub></td>
  </tr>
  <tr>
    <td><img src="imagens/cidade.webp" alt="Cidade de chips e prédios de linha com um yin-yang de cromo no céu."><br><sub><b>A cidade.</b> Chips no lugar das ruas e um yin-yang de cromo no céu.</sub></td>
    <td><img src="imagens/sobre.webp" alt="Seção Sobre com uma cruz de cromo e arame farpado."><br><sub><b>Sobre.</b> A cruz se forma de pontos e vira metal.</sub></td>
  </tr>
  <tr>
    <td><img src="imagens/stack.webp" alt="Seção Stack com Atlas carregando um globo de cromo."><br><sub><b>Stack.</b> Atlas carrega um globo cheio de números.</sub></td>
    <td><img src="imagens/projetos.webp" alt="Seção Projetos entre duas colunas feitas de pontos."><br><sub><b>Projetos.</b> Os cartões ficam entre colunas feitas de pontos.</sub></td>
  </tr>
  <tr>
    <td><img src="imagens/radio.webp" alt="Rádio de carro em cromo tocando uma estação dos anos 90."><br><sub><b>Rádio.</b> Estações ao vivo, com o som desenhado em letras.</sub></td>
    <td><img src="imagens/contato.webp" alt="Duas mãos feitas de pontos quase se tocando sobre o chão xadrez."><br><sub><b>Contato.</b> As mãos se tocam e a conexão se abre.</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/celular.webp" width="100%" alt="Quatro telas do site no celular: nome, olho, Sobre e rádio."></p>

No celular é o mesmo passeio, com as cenas remontadas para a tela em pé e um rádio menor.

<h2><img src="docs/faixa-bastidores.webp" width="100%" alt="Bastidores"></h2>

| Decisão | Por quê |
|---|---|
| **Um palco 3D só, fixo atrás da página** | As cenas trocam dentro dele. Por cima, a página continua sendo HTML comum, que se lê e se navega pelo teclado. |
| **A rolagem é a do navegador** | Nenhuma biblioteca segura a página. Imagem e som seguem a mesma posição da rolagem. |
| **O nome não é um modelo 3D** | São desenhos planos com a espessura calculada na placa de vídeo. Dá volume e reflexo de metal sem baixar uma malha pesada. |
| **O que sai da tela para** | Animação que ninguém está vendo não gasta bateria nem placa de vídeo. |
| **A qualidade se ajusta sozinha** | O site mede cada quadro e baixa a resolução quando a máquina aperta. Numa placa integrada simples (AMD Vega 3), a descida inteira ficou em 60 quadros por segundo. |
| **Os 21 sons nasceram de código** | Cada um é sintetizado por um script, sem banco de áudio. |
| **O rádio é de verdade** | Toca estações ao vivo de anos 80, 90 e 2000, vaporwave, synthwave e city pop. O visor analisa o som em 17 faixas. |
| **Animação é escolha de quem visita** | Se o sistema pede menos movimento, a página abre parada, com um botão para ligar as animações. |
| **Nenhuma chave no navegador** | O formulário passa por uma função no servidor, com validação, armadilha para robôs e limite de envios. |

<h2><img src="docs/faixa-stack.webp" width="100%" alt="Stack"></h2>

```text
interface   React 19 · Vite 8 · Tailwind CSS
3D          Three.js · React Three Fiber · shaders em GLSL
texto       GSAP, no efeito de terminal
som         Web Audio API
contato     Netlify Functions · Resend
testes      Vitest · mais de 180 testes
```

<p align="center"><img src="docs/pomba.webp" width="100%" alt="Pomba em voo entre nuvens de pontos, com as asas se desfazendo em código."></p>

## Licença

© Lucas Silva. Todos os direitos reservados. Veja [LICENSE](LICENSE).
