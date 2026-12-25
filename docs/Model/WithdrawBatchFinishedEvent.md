# WithdrawBatchFinishedEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Identificador do lote na PayZu. |
**client_reference** | **string** | Referência do lote. |
**amount** | **float** | Valor total do lote, em reais. |
**status** | **string** | &#x60;FINISHED&#x60;: todos os itens foram processados ou recusados. |
**item_count** | **int** | Quantidade de itens do lote. |
**summary** | [**\PayZu\Pix\Model\WithdrawBatchFinishedEventSummary**](WithdrawBatchFinishedEventSummary.md) |  |
**created_at** | **\DateTime** | Data da criação do lote, em ISO 8601. |
**queued_at** | **\DateTime** | Data da entrada na fila de processamento. |
**pending_at** | **\DateTime** | Data do início do processamento. |
**finished_at** | **\DateTime** | Data do fim do processamento. |
**updated_at** | **\DateTime** | Data da última atualização do lote ou de um item dele. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
