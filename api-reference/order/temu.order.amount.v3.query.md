# temu.order.amount.v3.query

**Get order amount api**

This API currently applies to orders from Argentina that are sold within Argentina.

**Method:** POST  
**URL:** https://openapi-b-global.temu.com/openapi/router

---

## Common Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| type | 4 | No |  |
| app_key | 4 | No |  |
| access_token | 4 | No |  |
| sign | 4 | No |  |
| timestamp | 4 | No |  |
| data_type | 4 | No |  |
| version | 4 | No |  |

## Request Parameters

| Parameter | Type | Required | Description | Example |
|---|---|---|---|---|
| parentOrderSn | 4 | No |  |  |

## Response Parameters

| Parameter | Type | Required | Description | Example |
|---|---|---|---|---|
| success | 5 | No |  |  |
| errorCode | 1 | No |  |  |
| errorMsg | 4 | No |  |  |
| result | 6 | No |  |  |

## Error Codes

| Error Code | Message |
|---|---|
| 140020015 | This API is not applicable to the country or region where the current store is located. |
| 140020002 | Order not found |

## Request Example

```bash
curl -X POST \
'https://openapi-b-global.temu.com/openapi/router' \
 -H 'content-type: application/json' \
 -d '{
  "access_token" : "test",
  "app_key" : "test",
  "parentOrderSn" : "test",
  "sign" : "test",
  "data_type" : "test",
  "type" : "test",
  "version" : "test",
  "timestamp" : "test"
}'
```

## Response Example

```json
{
  "result" : {
    "parentOrderMap" : {
      "parentOrderSn" : "test",
      "salesProceeds" : {
        "basePriceDiscountedTotal" : {
          "currency" : "test",
          "amount" : 1
        },
        "estimatedSettlementTotal" : {
          "currency" : "test",
          "amount" : 1
        },
        "basePriceSellerDiscount" : {
          "currency" : "test",
          "amount" : 1
        },
        "shippingCustomerTotalTaxIncl" : {
          "currency" : "test",
          "amount" : 1
        },
        "shippingTemuDiscountTotalTaxIncl" : {
          "currency" : "test",
          "amount" : 1
        },
        "estimatedDeduction" : {
          "currency" : "test",
          "amount" : 1
        },
        "basePriceOff" : {
          "currency" : "test",
          "amount" : 1
        },
        "basePriceTotal" : {
          "currency" : "test",
          "amount" : 1
        },
        "shippingTotalTaxIncl" : {
          "currency" : "test",
          "amount" : 1
        }
      },
      "customerPaid" : {
        "retailPriceDiscountedTotalTaxIncl" : {
          "currency" : "test",
          "amount" : 1
        },
        "productRefundsTotal" : {
          "currency" : "test",
          "amount" : 1
        },
        "customerPaidTotal" : {
          "currency" : "test",
          "amount" : 1
        },
        "retailPriceTotalTaxIncl" : {
          "currency" : "test",
          "amount" : 1
        },
        "retailPriceSellerDiscountTaxIncl" : {
          "currency" : "test",
          "amount" : 1
        },
        "shippingDiscountedTotalTaxIncl" : {
          "currency" : "test",
          "amount" : 1
        },
        "shippingTemuDiscountTotalTaxIncl" : {
          "currency" : "test",
          "amount" : 1
        },
        "retailPriceTemuDiscountTaxIncl" : {
          "currency" : "test",
          "amount" : 1
        },
        "shippingTotalTaxIncl" : {
          "currency" : "test",
          "amount" : 1
        }
      }
    },
    "orderList" : [ {
      "quantity" : 1,
      "orderSn" : "test",
      "retailPriceTotalTaxIncl" : {
        "currency" : "test",
        "amount" : 1
      },
      "basePriceSellerDiscount" : {
        "currency" : "test",
        "amount" : 1
      },
      "shippingTemuDiscountTotalTaxIncl" : {
        "currency" : "test",
        "amount" : 1
      },
      "unitRetailPriceTaxIncl" : {
        "currency" : "test",
        "amount" : 1
      },
      "basePriceOff" : {
        "currency" : "test",
        "amount" : 1
      },
      "basePriceDiscountedTotal" : {
        "currency" : "test",
        "amount" : 1
      },
      "estimatedSettlementTotal" : {
        "currency" : "test",
        "amount" : 1
      },
      "retailPriceDiscountedTotalTaxIncl" : {
        "currency" : "test",
        "amount" : 1
      },
      "unitBasePrice" : {
        "currency" : "test",
        "amount" : 1
      },
      "shippingCustomerTotalTaxIncl" : {
        "currency" : "test",
        "amount" : 1
      },
      "estimatedDeduction" : {
        "currency" : "test",
        "amount" : 1
      },
      "retailPriceTemuDiscountTaxIncl" : {
        "currency" : "test",
        "amount" : 1
      },
      "basePriceTotal" : {
        "currency" : "test",
        "amount" : 1
      },
      "shippingTotalTaxIncl" : {
        "currency" : "test",
        "amount" : 1
      }
    } ],
    "warning" : [ "test", "test" ]
  },
  "errorCode" : 1,
  "success" : true,
  "errorMsg" : "test"
}
```