ActiveMerchant is predicated on the idea of providing a common Ruby API to payment gateway API's. Towards this goal, this (currently very rough draft form) Patterns & Standards guide seeks to lay out what that common API is, how to test it, and what is within the scope of it.

Currently this document is broken down by public API - where each API can potentially encompass multiple public methods - and then further by sections on expected behavior and testing guidelines.

## API's

### `purchase`

This is the bare minimum API for a gateway to support, and consists of a single call:

```ruby
def purchase(amount, payment_method, options={})
```

This method is expected to authorize payment and transparently trigger eventual settlement. Preferably it is implemented as a single call to the gateway, but it can also be implemented as chained `authorize` and `capture` calls.

Arguments:
- [`amount`](#amount)
- [`payment_method`](#payment_method)
- [`options`](#options)

## Standard Arguments

### `amount`

The amount to charge as an integer (never a float). In the case of currencies that support fractional amounts, should be the integer amount of the smallest fractional (so, in the case of USD, the integer number of cents).

### `payment_method`

The instrument to charge. *The minimum instrument required to be supported is a bare credit card;* ActiveMerchant does not support gateways that solely allow transacting against tokens acquired elsewhere.

Currently supported instruments:

- `CreditCard`: As per above, a raw credit card, including a PAN at a minimum.
- `BankAccount`: Checking account information, for echeck transactions.
- `String`: Representation of a payment method tokenized via [`store`](#store)
- `String`: Representation of a previous transaction that can be transacted against ("reference transaction")

### `options`

Gateway-specific options hash, that nevertheless has some standard keys:

- `:billing_address`
- `:shipping_address`
- `:ip`
- `:email`
- `:order_id`

Beyond the standard keys, *optional* additional information can be included from the options hash in the gateway request.