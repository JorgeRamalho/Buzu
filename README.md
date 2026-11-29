# Buzzu

Portal de mobilidade urbana para quem se desloca de ônibus por Curitiba.

🌐 **Site:** [https://buzzu.vercel.app/](https://buzzu.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/Buzu](https://github.com/JorgeRamalho/Buzu)

## Sobre

O Buzzu reúne, em uma página, o planejamento de rotas, a consulta de linhas e tubos do sistema integrado e uma área de conta para o cartão-transporte. O catálogo local de linhas e pontos cobre a cidade, e o traçado nas ruas aparece no mapa quando a origem e o destino estão definidos.

## Funcionalidades

- Planejar uma viagem informando origem e destino, com opções de linhas e o desenho do trajeto nas ruas
- Escolher tubos, estações e terminais de Curitiba como origem ou destino
- Usar a localização do navegador como ponto de partida
- Ver o mapa da operação e as próximas partidas por região ou ponto
- Pesquisar linha, tubo ou endereço
- Criar conta e entrar na área do cartão (o saldo e a recarga dependem da integração com a URBS e com o provedor de pagamento)
- Consultar privacidade, LGPD e cookies, com aviso de consentimento

## Tecnologias

- HTML, CSS e JavaScript
- Node.js 20 ou superior, com servidor HTTP nativo e sem dependências npm
- Leaflet para o mapa do trajeto
- OSRM para o traçado nas ruas; Google Maps quando a chave está configurada
- Catálogos locais em JSON (`data/linhas.json` e `data/tubos.json`)
- Vercel para a publicação do site e das rotas em `api/`

## Como executar

É preciso ter o Node.js 20 ou superior instalado.

```bash
git clone https://github.com/JorgeRamalho/Buzu.git
cd Buzu
npm run dev
```

O portal abre em `http://localhost:3000`.

Para definir porta, chave do Google Maps, endereços da URBS ou pagamento, copie `.env.example` para `.env`. Sem esse arquivo, o servidor usa a porta 3000, o catálogo local e dados de demonstração nas partidas.

`npm start` sobe o mesmo servidor sem recarregar os arquivos ao salvar. `npm run test:routes` executa os testes de planejamento de rota.

## Estrutura do projeto

A organização das pastas também está descrita em [`docs/architecture.md`](docs/architecture.md).

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Entrada do site |
| `privacy.html` | Privacidade, LGPD e cookies |
| `src/client/` | Scripts e estilos da interface |
| `src/server/` | API e servidor local |
| `api/` | Rotas publicadas na Vercel |
| `data/` | Catálogo local de linhas e tubos |
| `docs/` | Documentação extra |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
