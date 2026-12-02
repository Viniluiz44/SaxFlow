# SaxFlow 0.3 — MIDI fiel + partitura

## Executar
1. Extraia o ZIP.
2. Abra a pasta no VS Code.
3. Abra `index.html` com Live Server.
4. Use "Escolher MIDI".

É necessária conexão com a internet para carregar o parser MIDI via CDN.

## Regras desta versão
- Cada evento de nota mantém o número MIDI (`midi`), o início (`time`) e a duração (`duration`) fornecidos pelo arquivo.
- Não há transposição automática de +9 semitons.
- A partitura lê a altura diretamente do número MIDI e permite escolher clave de sol ou fá.
- Andamento, fórmula de compasso e armadura são lidos dos metadados MIDI quando disponíveis.
- Se não houver armadura no arquivo, uma tonalidade é estimada para informação; isso não altera notas MIDI.
- A grafia enarmônica pode ser alternada entre automática, sustenidos e bemóis sem alterar o número MIDI.
- O player tem controles de tocar, pausar, parar e velocidade; esta versão é uma visualização de timeline com som ainda não incluído.

## Limitações importantes
MIDI padrão normalmente não registra a clave nem contém toda a intenção de grafia da partitura. A clave é selecionável e sol (treble) é o padrão para sax alto. Armadura ausente é estimada, não recuperada. A notação visual é uma representação inicial: ainda não é um gravador profissional com pausas, vozes, ligaduras, agrupamento rítmico e grafia editorial completos. O mapa de digitação é uma tabela inicial, não validada para todas as notas, oitavas e digitações alternativas do sax alto.
