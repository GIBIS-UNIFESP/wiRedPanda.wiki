## Categorias de Branches

### 🎯 Branches Principais de Desenvolvimento

| Branch | Status | Propósito |
|--------|--------|-----------|
| `origin/master` | **ESTÁVEL** | Branch principal de produção; versões estáveis e ponto de integração para código de produção |
| `origin/mcp` | **ATIVO** | Branch atual de desenvolvimento; trabalho ativo na refatoração de IC e organização de testes |
| `origin/dev` | **DESATUALIZADO** | Branch histórico de desenvolvimento; parece supersedido pelo branch mcp |

---

### 🔧 Branches de Desenvolvimento de Funcionalidades

#### Exportação/Geração de Código Arduino

| Branch | Propósito |
|--------|-----------|
| `origin/arduino` | Desenvolvimento original da funcionalidade de exportação para Arduino |
| `origin/arduino2` | Iteração 2 do conversor Arduino com suporte melhorado a elementos |
| `origin/arduino4` | Iteração 4 com melhorias de ordenação |
| `origin/arduino5` | Reescrita maior do mecanismo de geração de código |
| `origin/arduino6` | Última/mais avançada implementação de geração Arduino |
| `origin/arduino_claude` | Melhorias assistidas por Claude com detecção de bordas |

#### Simulação e Timing

| Branch | Propósito |
|--------|-----------|
| `origin/simulation` | Melhorias de simulação; foco em saída limpa e testes |
| `origin/temporal_simulation2` | Melhorias de exibição de simulação temporal/timing |

#### Funcionalidades IC (Circuito Integrado)

| Branch | Propósito |
|--------|-----------|
| `origin/global_ic` | Desenvolvimento da funcionalidade de tratamento de IC global |
| `origin/global_ic2` | Iteração 2 de IC global |
| `origin/global_ic3` | Iteração 3 de IC global |
| `origin/ic3_global` | Abordagem alternativa de refatoração de IC global |

#### Funcionalidades Wireless/Comunicação

| Branch | Propósito |
|--------|-----------|
| `origin/wireless_nodes` | Funcionalidade inicial de rede wireless |
| `origin/wireless_nodes2` | Iteração 2 com melhorias de UI |
| `origin/wireless_nodes3` | Adições de documentação Claude |
| `origin/wireless_nodes4` | Correção para propagação de sinal wireless |
| `origin/wireless_nodes7` | Última iteração corrigindo comportamento de morphing |

#### Exportação Verilog

| Branch | Propósito |
|--------|-----------|
| `origin/verilog` | Desenvolvimento de funcionalidade de exportação Verilog |
| `origin/verilog_claude` | Trabalho em progresso de exportação Verilog assistido por Claude |

#### Outras Funcionalidades

| Branch | Propósito |
|--------|-----------|
| `origin/undo_redo` | Melhorias de funcionalidade desfazer/refazer |
| `origin/fuzzing` | Melhorias em fuzzing e testes de segurança |

---

### 📊 Branches de Qualidade de Código e Testes

| Branch | Propósito |
|--------|-----------|
| `origin/coverage` | Análise de cobertura de código e melhorias |
| `origin/coverage2` | Iteração 2 de testes de cobertura |
| `origin/coverage3` | Iteração 3 de testes de cobertura |

---

### 📚 Branches de Documentação e Planejamento

| Branch | Propósito |
|--------|-----------|
| `origin/documentation` | Manutenção de tradução e documentação |
| `origin/claude_plans` | Documentação de planejamento estratégico |
| `origin/contributing.md` | Diretrizes de contribuição e documentação de fluxo de trabalho |

---

### 🚀 Branches Fixos de Produção e Deployment

| Branch | Propósito |
|--------|-----------|
| `origin/site` | Pipeline de deployment do site - branch fixo para produção |
| `origin/wasm` | Pipeline de deployment de WebAssembly - branch fixo para produção |

---

### 🏗️ Infraestrutura de Deployment e Build

| Branch | Propósito |
|--------|-----------|
| `origin/release` | Branch de lançamento para builds de produção |

---

### 🤖 Automação (Dependabot)

| Branch | Propósito |
|--------|-----------|
| `origin/dependabot/github_actions/actions/checkout-6` | Atualização automática de dependência para ação checkout |
| `origin/dependabot/github_actions/actions/upload-artifact-6` | Atualização automática de dependência para ação upload-artifact |

---

### 🗑️ Branches Desativos/Abandonados (Inativos 1+ anos)

| Branch | Status |
|--------|--------|
| `origin/frog` | **ABANDONADO** - Sem desenvolvimento ativo |
| `origin/temp` | **DESATUALIZADO** - Pasta de trabalho temporária |
| `origin/temp2` | **DESATUALIZADO** - Pasta de trabalho temporária |
| `origin/temp3` | **DESATUALIZADO** - Trabalho temporário antigo |
