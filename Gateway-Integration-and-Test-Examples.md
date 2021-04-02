## Gateway Examples

Below are links to successful gateway integrations of varying complexity. Please use these as reference resources when building your own gateway integration.

[Cams Gateway](https://github.com/activemerchant/active_merchant/blob/master/lib/active_merchant/billing/gateways/cams.rb)

* Utilizes post JSON formatting for requests
* STANDARD_ERROR_CODE mapping

[CyberSource Gateway](https://github.com/activemerchant/active_merchant/blob/master/lib/active_merchant/billing/gateways/cyber_source.rb)

* Utilizes xml formatting for requests
* Includes integration with Spreedly’s stored credential framework

[NMI Gateway](https://github.com/activemerchant/active_merchant/blob/master/lib/active_merchant/billing/gateways/nmi.rb)

* Utilizes post JSON formatting for requests
* Includes integration with Spreedly’s stored credential framework

[Stripe Gateway](https://github.com/activemerchant/active_merchant/blob/master/lib/active_merchant/billing/gateways/stripe.rb)

* Utilizes post JSON formatting for requests
* STANDARD_ERROR_CODE mapping
* Apple Pay as payment type

## Test Examples

Below are links to live gateway tests that can be used as reference for building successful test files. Test templates are generated with the gateway skeleton so by completing the templates, you’ll be well on your way to integrating your new gateway into Active Merchant!

**Remote**

[Cams Gateway](https://github.com/activemerchant/active_merchant/blob/master/test/remote/gateways/remote_cams_test.rb)

* Straightforward, basic tests

[CyberSource Gateway](https://github.com/activemerchant/active_merchant/blob/master/test/remote/gateways/remote_cyber_source_test.rb)

* Includes tests for passing additional data, stored credential, and 3DS

[NMI Gateway](https://github.com/activemerchant/active_merchant/blob/master/test/remote/gateways/remote_nmi_test.rb)

* Includes tests for passing additional options, stored credential, 3DS, and e-checks

[Stripe Gateway](https://github.com/activemerchant/active_merchant/blob/master/test/remote/gateways/remote_stripe_test.rb)

* Includes extensive testing for things like payment tokens, token strings, transactions with metadata, and error codes

**Unit**

[Cams Gateway](https://github.com/activemerchant/active_merchant/blob/master/test/unit/gateways/cams_test.rb)

[CyberSource Gateway](https://github.com/activemerchant/active_merchant/blob/master/test/unit/gateways/cyber_source_test.rb)

[NMI Gateway](https://github.com/activemerchant/active_merchant/blob/master/test/unit/gateways/nmi_test.rb)

[Stripe Gateway](https://github.com/activemerchant/active_merchant/blob/master/test/unit/gateways/stripe_test.rb)