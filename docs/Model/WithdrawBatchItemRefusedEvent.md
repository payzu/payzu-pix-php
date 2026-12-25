# WithdrawBatchItemRefusedEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Identificador do item na PayZu. |
**batch_id** | **string** | Identificador do lote. É o &#x60;id&#x60; do aviso &#x60;WITHDRAW_BATCH_FINISHED&#x60;. |
**position** | **int** | Posição do item no lote. |
**client_reference** | **string** | Referência do item. |
**amount** | **float** | Valor do item, em reais. |
**pix_key** | **string** | Chave Pix de destino. |
**pix_type** | **string** | Tipo da chave: &#x60;cpf&#x60;, &#x60;cnpj&#x60;, &#x60;email&#x60;, &#x60;phone&#x60; ou &#x60;evp&#x60; (chave aleatória). |
**description** | **string** | Descrição informada no item. |
**virtual_account** | **string** | A subconta virtual informada no item. |
**status** | **string** | &#x60;REFUSED&#x60;: o item foi recusado e não virou saque. |
**refusal** | [**\PayZu\Pix\Model\WithdrawBatchItemRefusedEventRefusal**](WithdrawBatchItemRefusedEventRefusal.md) |  |
**created_at** | **\DateTime** | Data da criação do item, em ISO 8601. |
**queued_at** | **\DateTime** | Data da entrada na fila de processamento. |
**refused_at** | **\DateTime** | Data da recusa. |
**updated_at** | **\DateTime** | Data da última atualização do item. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
