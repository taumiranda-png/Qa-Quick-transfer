# 🔌 Contrato de API — TMF637 Product Inventory (Quick Transfer / Wearables)

Documentação técnica resumida da API utilizada na consulta de perfil de SIM card / eSIM para processos de transferência entre dispositivos (como Transferência Rápida Android e Wearables).

---

## 📌 Visão Geral da Especificação

* **Padrão:** TMF637 — Product Inventory (OpenAPI 3.0.0)
* **Operação Principal:** `GET /tmf/iot/wearables/productinventory/product` (`listProductInventoryManagement`)
* **Objetivo:** Consultar o perfil do assinante/SIM card envolvido na transferência entre aparelhos, validando elegibilidade e plano associado.
* **Autenticação:** Basic Auth, Bearer Token, API Key ou OAuth2.

---

## 📥 Parâmetros da Requisição

### Headers Obrigatórios

| Parâmetro | Tipo | Descrição | Exemplo Fictício |
| :--- | :--- | :--- | :--- |
| `correlatorId` | string | Identificador único de rastreamento ponta a ponta da transação | `TP000002322026051109365100001` |
| `country` | string | Código do país de origem da operação (ISO 3166-1 alfa-3) | `BRA` |
| `providerId` | string | Identificador do provedor de serviço | `ASP_FICTICIO` |
| `enterpriseId` | string | Identificador da conta corporativa | `EMP_DEMO` |

*(Headers opcionais rastreados: `userName`, `aspCallBackUrl`, `messageUUID`, `requestDate`, `senderBy`, `ipClient`, `ipServer`.)*

### Query Parameters

| Parâmetro | Obrigatório | Descrição | Exemplo Fictício |
| :--- | :--- | :--- | :--- |
| `relatedParty.role` | Sim | Papel da parte relacionada (`customer` ou `user`) | `customer` |
| `relatedParty.identifierType` | Sim | Tipo do identificador enviado | `msisdn` |
| `realizingResource.id` | Sim | ICCID primário (chip de origem) para localizar o assinante | `8955000000000000001` |
| `category.name` | Não | Categoria da operação | `Android-Transfer` |
| `relatedParty.id` | Não | MSISDN da linha envolvida | `5511900000001` |
| `realizingResource.type` | Não | Tipo do recurso consultado | `esim` |
| `realizingResource.characteristic.name` | Não | Nome da característica do recurso | `RequestingDevice` |
| `realizingResource.characteristic.value` | Não | Tipo do dispositivo solicitante | `primary` |

---

## 📤 Respostas e Cenários de Validação (QA)

| Código HTTP | Status | Comportamento Esperado |
| :--- | :--- | :--- |
| **200** | OK | Retorna o objeto `partyProfile` (ex.: `profileType`) vinculado ao MSISDN/ICCID consultado ou estrutura de falha de negócio (`errorList`). |
| **400** | Bad Request | Parâmetro obrigatório ausente ou formato inválido (ex.: `correlatorId` ou `realizingResource.id` inválido), retornando `GenericFault`. |
| **401 / 403** | Unauthorized / Forbidden | Falha de autenticação ou falta de permissão para o `providerId` / `enterpriseId` informado. |
| **404** | Not Found | Assinante ou ICCID não localizado na base de inventário. |
| **405** | Method Not Allowed | Método HTTP não suportado no endpoint (apenas `GET` permitido). |
