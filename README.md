# Inventário de Pendência

Aplicativo para confrontar o relatório de pendências com a mercadoria que está fisicamente no armazém, bipando as etiquetas das caixas — e apontando exatamente **qual volume falta** (ex.: o volume 2/5 de um CTE), não só quantos faltam.

**Usar agora:** https://luisnr35.github.io/inventario-de-pendencia/

## O problema

Na conferência manual de pendências, saber que faltam 2 volumes de um CTE não resolve: é preciso saber *quais* são, registrar avaria quando ela aparece e não deixar nenhuma pendência esquecida sem solução.

## O que o aplicativo faz

- Importa o relatório de pendências em planilha **Excel ou CSV** e ativa a conferência automaticamente
- Lê o código de barras da etiqueta pela **câmera do celular**, por foto ou digitado
- Identifica o **volume exato que falta** (ex.: 2/5), quando a etiqueta traz o número do volume
- Avisa bipagem duplicada sem contar duas vezes
- Classifica cada item como **faltando, parcial, excedente ou não consta no relatório**, com barra de progresso
- Registra **avaria** com foto pela câmera ou descrição escrita
- Campo **“Solução do problema”** (minuta) com **alarme persistente**: pendência sem solução avisa a cada abertura do aplicativo, até ser resolvida
- **Bip sonoro e vibração** na bipagem, com tons diferentes para acerto e erro
- **Voz falada em português** anunciando o resultado da bipagem e as pendências na abertura
- **Consulta de CTE por voz ou digitação**: responde se está faltando, com avaria, completo ou fora do relatório
- Estado **salvo no aparelho**: fechar e reabrir mantém o inventário e os alarmes
- Exporta o resultado em **CSV**, incluindo a coluna de volumes faltando

## Privacidade

Todo o processamento é local, no próprio aparelho. O relatório importado não é enviado para servidor nenhum.

## Como foi feito

Projeto nascido da minha rotina como Assistente de Distribuição (roteirização, monitoramento de entregas e conferência de CTEs): eu defini as regras operacionais a partir do processo real do armazém, testei e validei cada versão, com o código implementado com apoio de IA.

- **Versão web:** arquivo HTML único, sem instalação — abre no navegador do celular ou do PC (link acima)
- **Versão Android:** o mesmo aplicativo empacotado como APK, compilado e instalado no meu celular, com bip e voz nativos do Android e ícone próprio

## Linha do tempo

- **10/12/2026** — Criação do aplicativo e da regra de apontar o volume exato que falta
- **11/12/2026** — Publicação no GitHub Pages
- **12/12/2026** — Compilação e instalação do primeiro APK no celular
- **13/12/2026** — Bip e voz nativos do Android e ícone próprio, confirmados em uso

---

**Luis Fernando Nobre Rebello** — Tecnólogo em Logística, mais de 15 anos de operação em transportes, migrando para tecnologia com foco em automação de processos.
