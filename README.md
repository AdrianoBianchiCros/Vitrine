# Vitrine dos sistemas — Rossum

Página com os SaaS da Rossum: **https://app.rossum.com.br/saas/sistemas/**. Cada cartão leva ao painel do sistema
(ou aparece como "Em breve"). Página estática: `index.html` e a fonte Inter em `fontes/` (servida aqui, sem Google).

## Onde paramos

- **27/11/2026 — projeto próprio.** A vitrine saiu do repositório da Barbearia (pasta `vitrine/`) e virou este
  repositório, com publicação automática. Massagista passou a "Disponível" (`/saas/massagista/painel/`).

- **29/11/2026 — Clínica.** Cartão "Clínica" (`/saas/clinica/painel/`, ícone de cruz) como "Disponível". Enviar
  só depois da primeira publicação da Clínica (o `publicar-primeira-vez.sh` dela faz isso na ordem certa).

- **29/11/2026 — marca Rossum.** Logo da Rossum (`img/logo-rossum.png`, o mesmo do portal Admin) e "Rossum
  Tecnologia" no topo, ícone da aba (`img/favicon*`), título da página e rodapé ("© Rossum Tecnologia · CNPJ · rossum.com.br");
  destaque turquesa do logo no lugar do dourado da ABianchi. Saiu a linha "[preencher endereço] · Contato" do rodapé
  (volta quando endereço e e-mail estiverem definidos).

## Incluir ou ativar um sistema

Editar a lista `SISTEMAS` no fim do `index.html`:

```js
{
  nome: 'Massagista',
  descricao: 'Agenda por massagista, agendamento online, comanda, caixa e comissões.',
  endereco: '/saas/massagista/painel/',   // vazio enquanto não estiver no ar
  status: 'disponivel',                   // ou 'em-breve'
  icone: '…',                             // caminho SVG (viewBox 0 0 24 24, traço)
},
```

Depois, commit e push: a publicação envia sozinha.

## Publicação (HostGator)

`.github/workflows/publicar.yml` roda a cada push na `main` (ou à mão em Actions › Publicar na HostGator › Run
workflow): confere a conexão SSH e envia os arquivos por rsync para
`/home4/adri0667/app.rossum.com.br/saas/sistemas` (sem `--delete`: o que existir só no servidor fica intacto;
`.github`, `README.md` e `CLAUDE.md` não vão). Depois confere se a página responde.

**Para ligar (uma vez):** criar o repositório `AdrianoBianchiCros/Vitrine` no GitHub, dar push e cadastrar os
Secrets, **os mesmos valores da Massagista**:

| Secret | Valor |
|---|---|
| `SSH_HOST` | IP do servidor (`50.116.112.97`), nunca um domínio |
| `SSH_PORT` | `2222` |
| `SSH_USER` | `adri0667` |
| `SSH_KEY` | chave privada de publicação (a mesma da Barbearia) |
| `SSH_KNOWN_HOSTS` | a linha `ssh-ed25519 AAAA…` do servidor |

Para desligar a publicação: variável de repositório `PUBLICAR_AUTOMATICO` = `false`.
Se o GitHub "não conseguiu abrir conexão", é o firewall da HostGator: Re-run ou esperar 30–60 min.
