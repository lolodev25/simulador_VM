# Simulador de Hypervisor

Um simulador interativo de hypervisor desenvolvido em React que permite criar, gerenciar e monitorar máquinas virtuais.

## Deploy na Vercel

### Opção 1: Deploy Automático
1. Faça push do código para um repositório GitHub
2. Conecte o repositório na Vercel
3. Deploy automático será feito

### Opção 2: Deploy Manual
```bash
# Instalar Vercel CLI
npm i -g vercel

# Fazer deploy
vercel --prod
```

## Como Testar Localmente

### Teste Direto
1. Abra o arquivo `index.html` diretamente no navegador
2. Todas as funcionalidades estarão disponíveis

### Servidor Local
```bash
# Navegar para o diretório
cd /caminho/para/o/projeto

# Iniciar servidor
npm start
# ou
python3 -m http.server 3000

# Abrir: http://localhost:3000
```

## Funcionalidades Testáveis

### 1. Criação de VMs
- Clique em "Criar Nova VM"
- Preencha os dados (nome, OS, recursos)
- Teste validação de recursos insuficientes

### 2. Gerenciamento de VMs
- Ligar/Desligar VMs
- Pausar VMs em execução
- Deletar VMs (com confirmação)

### 3. Monitoramento
- Visualizar uso de recursos do host
- Acompanhar uso de CPU/RAM das VMs
- Ver tempo de atividade (uptime)

### 4. Simulação
- Clique em "Iniciar Simulação"
- Observe as métricas mudando em tempo real
- Teste o escalonamento Round Robin

## Testes Específicos

### Teste 1: Validação de Recursos
1. Crie uma VM com 8 cores de CPU
2. Tente criar outra VM com 2 cores
3. Deve mostrar erro "CPU insuficiente"

### Teste 2: Estados da VM
1. Crie uma VM
2. Ligue a VM (botão verde)
3. Pause a VM (botão amarelo)
4. Desligue a VM (botão vermelho)

### Teste 3: Simulação em Tempo Real
1. Crie 2-3 VMs e ligue todas
2. Inicie a simulação
3. Observe as barras de CPU/RAM mudando
4. Verifique o escalonamento Round Robin

### Teste 4: Interface Responsiva
1. Redimensione a janela do navegador
2. Teste em diferentes tamanhos de tela
3. Verifique se o layout se adapta

## Correções Implementadas

- ✅ Corrigidos erros de template literals
- ✅ Removidos emojis (substituídos por texto)
- ✅ Substituído alert/confirm por modais customizados
- ✅ Adicionado sistema de notificações
- ✅ Melhorada a experiência do usuário

## Estrutura dos Arquivos

```
trabalho_evelly_cpu/
├── trabalho.js          # Código React original (corrigido)
├── index.html           # Versão executável completa
├── teste.html           # Teste de componentes
├── package.json         # Dependências do projeto
└── README.md           # Este arquivo
```

## Tecnologias Utilizadas

- React 18
- Lucide React (ícones)
- Tailwind CSS (estilos)
- JavaScript ES6+

## Problemas Conhecidos

- O código usa CDN para as bibliotecas (funciona offline limitado)
- Não há persistência de dados (VMs são perdidas ao recarregar)
- Simulação é básica (não representa hypervisor real)

## Melhorias Futuras

- Adicionar persistência local (localStorage)
- Implementar migração de VMs
- Adicionar métricas históricas
- Melhorar algoritmos de escalonamento
- Adicionar snapshots de VMs
