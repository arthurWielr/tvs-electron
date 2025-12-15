# Travessia - Sistema de Gerenciamento de Processos

## 🚀 Deployment em Ambiente de Produção - Rede Compartilhada

### ⚡ Quick Start

1. **Testar acesso à rede**:
   ```bash
   npm run test-network
   ```

2. **Build de produção**:
   ```bash
   npm run build
   ```

3. **Instalar em todas as máquinas**:
   - Execute o instalador em `dist/Travessia Setup 2.0.0.exe`

---

## 📁 Estrutura de Pastas

### Desenvolvimento (Local)
```
projeto/
├── main.js
├── server.js
├── renderer.js
├── ui/
│   └── index.html
├── data/                    ← Pasta LOCAL (desenvolvimento)
│   ├── dados_DER.json
│   ├── dados_FCA.json
│   ├── export_outlook.json
│   └── statuses.json
└── node_modules/
```

### Produção (Rede)
```
J:\SA\PEEM\Travessia\data\   ← Pasta REDE (produção)
├── dados_DER.json
├── dados_FCA.json
├── export_outlook.json
└── statuses.json
```

---

## 🔧 Pré-requisitos

### Servidor de Rede
- Pasta compartilhada criada: `\\[SERVIDOR]\SA\PEEM\Travessia\data`
- Permissões configuradas para os 7 usuários (leitura + escrita)
- Espaço em disco suficiente (mínimo 100MB recomendado)

### Cada Estação de Trabalho
- Windows 7 ou superior
- Unidade J: mapeada para `\\[SERVIDOR]\SA\PEEM\Travessia`
- Acesso de rede estável
- .NET Framework 4.5+ (geralmente já instalado)

---

## 📋 Checklist de Instalação

### 1️⃣ Preparar Servidor de Rede

```bash
# No servidor, criar estrutura:
mkdir J:\SA\PEEM\Travessia\data

# Copiar arquivos JSON iniciais
copy dados_DER.json J:\SA\PEEM\Travessia\data\
copy dados_FCA.json J:\SA\PEEM\Travessia\data\
copy export_outlook.json J:\SA\PEEM\Travessia\data\
```

### 2️⃣ Configurar Permissões

No servidor, nas propriedades da pasta `J:\SA\PEEM\Travessia\data`:
- **Segurança** → **Editar**
- Adicionar grupo/usuários
- Marcar:
  - ✅ Leitura
  - ✅ Escrita
  - ✅ Modificação

### 3️⃣ Mapear Unidade em Cada Máquina

```cmd
net use J: \\[SERVIDOR]\SA\PEEM\Travessia /persistent:yes
```

Ou via interface gráfica (Explorador de Arquivos).

### 4️⃣ Testar Acesso

Em cada máquina:

```cmd
# Testar conectividade
ping [SERVIDOR]

# Testar acesso à pasta
dir J:\SA\PEEM\Travessia\data

# Executar script de teste (na pasta do projeto)
npm run test-network
```

### 5️⃣ Build e Distribuição

No ambiente de desenvolvimento:

```bash
# Instalar dependências
npm install

# Testar em modo desenvolvimento
npm run dev

# Criar build de produção
npm run build
```

O instalador será criado em:
```
dist/Travessia Setup 2.0.0.exe
```

### 6️⃣ Instalação nas Estações

1. Copie o instalador para cada máquina
2. Execute como administrador (se necessário)
3. Siga o assistente de instalação
4. Inicie o aplicativo
5. Verifique se conecta à pasta de rede

---

## 🧪 Testes Pós-Instalação

### Teste Básico (1 usuário)

1. Abrir aplicativo
2. Verificar se dados são carregados
3. Marcar um processo como "Tratado"
4. Fechar e reabrir
5. Verificar se status foi mantido

### Teste Multi-Usuário (2+ usuários)

1. Abrir aplicativo em 2 máquinas diferentes
2. Usuário 1: Marcar processo X como "Tratado"
3. Usuário 2: Recarregar (F5) e verificar se vê a mudança
4. Usuário 2: Adicionar observação ao processo X
5. Usuário 1: Recarregar e verificar observação
6. Ambos: Tentar editar processos diferentes simultaneamente

---

## 🐛 Troubleshooting

### Erro: "Pasta de rede não está acessível"

**Sintomas**: Aplicativo não inicia ou mostra erro ao carregar

**Soluções**:

1. **Verificar mapeamento**:
   ```cmd
   net use
   ```
   Deve mostrar `J:` mapeado

2. **Reconectar unidade**:
   ```cmd
   net use J: /delete
   net use J: \\[SERVIDOR]\SA\PEEM\Travessia /persistent:yes
   ```

3. **Testar acesso**:
   ```cmd
   dir J:\SA\PEEM\Travessia\data
   ```

4. **Verificar permissões**: Contate administrador

### Erro: "Arquivo sendo usado"

**Sintomas**: Erro ao salvar alterações

**Causa**: Outro usuário está editando o mesmo arquivo

**Solução**: 
- Aguardar alguns segundos
- Sistema tentará automaticamente 3 vezes
- Se persistir, coordenar com outros usuários

### Performance Lenta

**Sintomas**: Aplicativo demora para carregar/salvar

**Causas possíveis**:
- Rede lenta
- Muitos usuários simultâneos
- Servidor sobrecarregado

**Soluções**:
1. Verificar velocidade de rede: `npm run test-network`
2. Verificar latência: `ping [SERVIDOR]`
3. Fechar aplicativos não utilizados
4. Contatar TI se problema persistir

### Dados Não Sincronizam

**Sintomas**: Alterações de um usuário não aparecem para outros

**Solução**:
- Recarregar página: F5
- Fechar e reabrir aplicativo
- Verificar se todos estão usando a mesma pasta de rede

---

## 🔐 Segurança e Backup

### Backup Automático (Recomendado)

Configure backup diário no servidor:

**Opção 1: Robocopy (Windows)**
```cmd
robocopy J:\SA\PEEM\Travessia\data D:\Backups\Travessia\%date% /MIR /R:3 /W:10
```

**Opção 2: Task Scheduler**
1. Abrir "Agendador de Tarefas"
2. Criar nova tarefa
3. Agendar para rodar diariamente
4. Executar script de backup

### Backup Manual

Copiar toda a pasta periodicamente:
```cmd
xcopy J:\SA\PEEM\Travessia\data D:\Backup\Travessia_%date%\ /E /I /Y
```

### Restauração

Em caso de perda de dados:
```cmd
xcopy D:\Backup\Travessia_[DATA]\ J:\SA\PEEM\Travessia\data\ /E /I /Y
```

---

## 📊 Monitoramento

### Logs

Os logs do aplicativo ficam em:
- Desenvolvimento: Console do Electron
- Produção: 
  - Windows: `%APPDATA%\Travessia\logs\`
  - Ou visualizar via DevTools (Ctrl+Shift+I no app)

### Endpoint de Status

Com o aplicativo rodando:
```
http://localhost:3000/api/network-status
```

Retorna status da conexão de rede.

---

## 👥 Usuários Simultâneos

### Capacidade
- **Suportado**: Até 7 usuários simultâneos
- **Testado**: 7 usuários em operação normal
- **Recomendado**: Coordenar trabalho para evitar edições simultâneas do mesmo processo

### Boas Práticas

✅ **Faça**:
- Salvar alterações frequentemente
- Recarregar dados ao retomar trabalho
- Comunicar equipe sobre processos críticos
- Usar filtros para trabalhar em subconjuntos

❌ **Evite**:
- Editar mesmo processo simultaneamente
- Deixar app aberto sem uso
- Fazer alterações massivas sem avisar equipe

---

## 🆘 Suporte

### Nível 1 - Usuário
1. Consultar este README
2. Executar `npm run test-network`
3. Reiniciar aplicativo

### Nível 2 - Administrador Local
1. Verificar mapeamento de rede
2. Verificar permissões
3. Consultar logs

### Nível 3 - TI
1. Verificar servidor
2. Verificar rede
3. Restaurar backup se necessário

---

## 📝 Changelog

### v2.0.0 - Suporte a Rede Compartilhada
- ✨ Suporte a pasta de rede compartilhada
- ✨ Retry automático para operações de rede
- ✨ Backup automático antes de sobrescrever
- ✨ Suporte a múltiplos usuários simultâneos
- ✨ Compatibilidade com VMs
- 🔧 Script de teste de rede
- 📚 Documentação completa

### v1.0.0 - Versão Inicial
- 📊 Gerenciamento de processos DER/FCA/Outlook
- 🏷️ Sistema de status e observações
- 📁 Armazenamento local

---

## 📜 Licença

ISC © CEMIG