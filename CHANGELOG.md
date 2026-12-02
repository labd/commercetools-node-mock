# CHANGELOG

## 5.2.0

### Minor Changes

- [#464](https://github.com/labd/commercetools-node-mock/pull/464) [`975b044`](https://github.com/labd/commercetools-node-mock/commit/975b044972730781bcf2c9c512809638ae92a906) Thanks [@tleguijt](https://github.com/tleguijt)! - Support the `setSku` and `setProductVariantKey` product update actions, so a variant's SKU or key can be changed on the staged projection, or on both projections with `staged: false`.

## 5.1.2

### Patch Changes

- [#462](https://github.com/labd/commercetools-node-mock/pull/462) [`fa6f2e2`](https://github.com/labd/commercetools-node-mock/commit/fa6f2e20e9b467b3f4b2109693f88e6597ef7002) Thanks [@jsm1t](https://github.com/jsm1t)! - Scope the in-store customer `password-token` endpoint to the store in the path, so it no longer issues a token for a customer with the same email in another store.

## 5.1.1

### Patch Changes

- [#458](https://github.com/labd/commercetools-node-mock/pull/458) [`29b4f36`](https://github.com/labd/commercetools-node-mock/commit/29b4f3635457aaea3e71339ca11e1eaf9a484a95) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Accept Money without type where TypedMoneyDraft is expected

## 5.1.0

### Minor Changes

- [#456](https://github.com/labd/commercetools-node-mock/pull/456) [`e595ad6`](https://github.com/labd/commercetools-node-mock/commit/e595ad6b30353747491e1850c83cf4358671805b) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Support `stores` on categories (`CategoryDraft.stores` and the `addStore`, `removeStore` and `setStores` update actions) and regenerate the draft schemas against the latest API reference.

- [#452](https://github.com/labd/commercetools-node-mock/pull/452) [`87109fa`](https://github.com/labd/commercetools-node-mock/commit/87109fa730ae8d49278fbae66aca00122e7cad16) Thanks [@kapilbathija-ct](https://github.com/kapilbathija-ct)! - Support `savedToLineItem` on product type attribute definitions (defaults to `true`) and the `setSavedToLineItem` update action

### Patch Changes

- [#454](https://github.com/labd/commercetools-node-mock/pull/454) [`5889da2`](https://github.com/labd/commercetools-node-mock/commit/5889da28a07ef6b7ffc221f29ab70fc5eb42e583) Thanks [@robertmoelker](https://github.com/robertmoelker)! - Scope in-store endpoints to the store in the path. Resources of another store are no longer listed and return a 404 by id or key. Global customers stay visible in every store.

## 5.0.3

### Patch Changes

- [#448](https://github.com/labd/commercetools-node-mock/pull/448) [`58b01d7`](https://github.com/labd/commercetools-node-mock/commit/58b01d78abcc9fe9df5cc925ed73fd9de2bf9ff5) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Store category ancestors so they expand from other resources, and delete a category's subtree (removing it from products) like commercetools does

## 5.0.2

### Patch Changes

- [#445](https://github.com/labd/commercetools-node-mock/pull/445) [`db3fd05`](https://github.com/labd/commercetools-node-mock/commit/db3fd0515b4f4d449b1349bf9313e8b54e224e5c) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Expand references on product projections fetched by id

## 5.0.1

### Patch Changes

- [#443](https://github.com/labd/commercetools-node-mock/pull/443) [`db5c4fb`](https://github.com/labd/commercetools-node-mock/commit/db5c4fb5719fb59d5081bc7b689044b40595bd6a) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Issue an in-store password token to a global customer. A customer assigned to no store can sign in to any store again; a customer assigned only to other stores is still refused.

## 5.0.0

### Major Changes

- [#428](https://github.com/labd/commercetools-node-mock/pull/428) [`28773de`](https://github.com/labd/commercetools-node-mock/commit/28773de9b2fd92eedc7504fb26a548b650e35412) Thanks [@korsvanloon](https://github.com/korsvanloon)! - Scope the `/me` and `as-associate` endpoints to the caller, and fail closed.
  
  **This is a breaking change.** Both scopes used to answer from the whole
  collection: `/me/orders/{id}` returned any order, and an associate-scoped
  request accepted any `associateId` and ignored the business unit in the path.
  A test asserting that a shopper cannot read someone else's order, or that an
  associate cannot see a colleague's cart, passed whether or not the code under
  test actually scoped its request.
  
  **`/me`** now answers for the customer or anonymous session the bearer token was
  issued for, and returns `403 insufficient_scope` without one. A resource
  belonging to someone else is `404`, not a leak. Resources created through `/me`
  are stamped with the caller.
  
  **`as-associate`** resolves the associate named in the path against the business
  unit named in the path, collects the permissions of their AssociateRoles, and
  enforces all 47 of them. `My` means the resource's customer is the acting
  associate; `Others` means a different customer in the same business unit. A list
  request with only the `My` permission is narrowed rather than refused; anything
  else missing returns `403 AssociateMissingPermission` carrying the permissions
  that would have sufficed. A resource of another business unit is `404`.
  
  **Migrating.** Tests that call these endpoints now need to say who is calling.
  A new `@labdigital/commercetools-mock/testing` entrypoint exports
  `customerSession`, `loginCustomer` and `anonymousSession` for `/me`, and
  `createAssociateScope` for the associate scope, which seeds the customer,
  associate role and business unit in one call.
  
  Identity resolution no longer depends on `enableAuthentication`: the mock always
  reads the identity from a token it issued, so scoping works without turning
  authentication on.
  
  Also in this change, because the scopes are unusable without them:
  
  - `POST /oauth/{projectKey}/anonymous/token` honours a supplied `anonymous_id`
    instead of always generating one.
  - `PaymentDraft.customer` and `anonymousId` are stored.
  - An order and a quote request created from a cart carry the cart's
    `businessUnit`.
  - `GET /me/active-cart` answers for the caller instead of returning the first
    active cart in the project.

### Minor Changes

- [#438](https://github.com/labd/commercetools-node-mock/pull/438) [`88f3808`](https://github.com/labd/commercetools-node-mock/commit/88f3808294c7cf494ab8f5eeb645cf5cd44d5db3) Thanks [@korsvanloon](https://github.com/korsvanloon)! - Support the seller's side of the quote flow:
  
  - Staged quotes and quotes are now stored when created, so they can be read and updated afterwards.
  - A staged quote is created from a submitted quote request only, checks `quoteRequestVersion`, prices the offer in a copy of the requested cart, and honours `quoteRequestStateToAccepted`.
  - A quote is created in the `Pending` state (it was `Accepted`) from an `InProgress` staged quote only, checks `stagedQuoteVersion`, carries the staged quote's `validTo`, `sellerComment`, business unit and store, and honours `stagedQuoteStateToSent`.
  - New staged quote update actions: `changeStagedQuoteState`, `setSellerComment` and `setValidTo`.
  - New quote update actions: `changeQuoteState` and `requestQuoteRenegotiation`. `DeclinedForRenegotiation` can only be reached through a renegotiation request.

- [#442](https://github.com/labd/commercetools-node-mock/pull/442) [`74ac7b5`](https://github.com/labd/commercetools-node-mock/commit/74ac7b503a5d70a11235e250a2354cca48076da0) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Support the `setCarrier` update action on shipping methods

- [#435](https://github.com/labd/commercetools-node-mock/pull/435) [`7a33c6b`](https://github.com/labd/commercetools-node-mock/commit/7a33c6b3ad6de5c3b519e4fb7c9666c47ce44cec) Thanks [@robertmoelker](https://github.com/robertmoelker)! - Support custom fields on addresses. `BaseAddress` is polymorphic between read and write, so address drafts can carry a `custom` field holding a `CustomFieldsDraft`. Drafts and update actions carrying such an address (customer, business unit, cart, order and channel) now resolve it to `CustomFields` against the referenced type, returning a 400 `ReferencedResourceNotFound` when the type does not exist. In strict mode the generated draft schemas accept and validate `custom` on an address.
  
  Customer and business unit creation, and the `addAddress` customer action, now go through the shared `createAddress` helper, which means the address `country` field is enforced there as well.

- [#430](https://github.com/labd/commercetools-node-mock/pull/430) [`2e8ae39`](https://github.com/labd/commercetools-node-mock/commit/2e8ae39d3090c677bde0252bb4b4438aca0d2e72) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Persist `expansionPaths`, `dependencies` and `additionalContext` when creating
  an API Extension.
  
  The Extension repository only copied `key`, `timeoutInMs`, `destination` and
  `triggers` out of the draft, so the three fields added by the 2026-03-12 API
  release were silently dropped on create. `POST /{projectKey}/extensions` with
  `expansionPaths` returned an extension without them, which made it look like
  the field was rejected. The `setExpansionPaths`, `setDependencies` and
  `setAdditionalContext` update actions were already implemented, so only the
  create path was affected.
  
  `dependencies` are now resolved through the storage layer like every other
  resource identifier, so they can be given by `key` as well as by `id` (on both
  create and `setDependencies`, which previously assumed `id` was set) and an
  unknown dependency returns a `ReferencedResourceNotFound` error instead of a
  reference with `id: undefined`.

### Patch Changes

- [#442](https://github.com/labd/commercetools-node-mock/pull/442) [`f45820e`](https://github.com/labd/commercetools-node-mock/commit/f45820e3ea8ab198c5b2681c884154d608ce8136) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Update dependencies

- [#433](https://github.com/labd/commercetools-node-mock/pull/433) [`74adf7c`](https://github.com/labd/commercetools-node-mock/commit/74adf7c49052ffea5807b5aa671303d1ad419663) Thanks [@robertmoelker](https://github.com/robertmoelker)! - Update astro (docs) to v7.* for security reasons

- [#432](https://github.com/labd/commercetools-node-mock/pull/432) [`756eb56`](https://github.com/labd/commercetools-node-mock/commit/756eb56ee0181719c55537e90cf84d9db25087ea) Thanks [@robertmoelker](https://github.com/robertmoelker)! - Enforce BusinessUnit key uniqueness within a project. Creating a business unit with a key that is already taken now returns a 400 `DuplicateField` error on the `key` field instead of silently storing a second unit under the same key.

- [#432](https://github.com/labd/commercetools-node-mock/pull/432) [`756eb56`](https://github.com/labd/commercetools-node-mock/commit/756eb56ee0181719c55537e90cf84d9db25087ea) Thanks [@robertmoelker](https://github.com/robertmoelker)! - `clear()` now also resets the auth store. Tokens issued before a `clear()` used to stay valid and keep resolving to customers and anonymous sessions that no longer existed, leaking identity between tests. Tests that issue a token (for example through `customerSession`) must do so after each `clear()`.

- [#436](https://github.com/labd/commercetools-node-mock/pull/436) [`8a8a282`](https://github.com/labd/commercetools-node-mock/commit/8a8a282d59094aec509650066cae97695f8f9be2) Thanks [@jsm1t](https://github.com/jsm1t)! - Fix `contains any` / `contains all` throwing on resources where the field is not
  set.
  
  The handler rejected any non-array value, so a predicate such as
  `custom(fields(orderNumbers contains any ("R-123")))` raised
  `The field 'orderNumbers' does not support this expression.` as soon as one
  resource in the collection lacked the field — failing the entire query rather
  than filtering that resource out. Real commercetools treats an unset set as
  having no members, so it simply does not match.
  
  An unset (`undefined` or `null`) field now evaluates to `false`. A field that is
  present but is not a set still raises a `PredicateError`, since that is a
  genuine type mismatch.

- [#434](https://github.com/labd/commercetools-node-mock/pull/434) [`cb56f14`](https://github.com/labd/commercetools-node-mock/commit/cb56f14e0686e6d7dba0e7c1ec0d889506387283) Thanks [@robertmoelker](https://github.com/robertmoelker)! - Scope customer email uniqueness to the stores a customer is assigned to. The same email can now be used in different stores, matching commercetools behaviour. Customers created through an in-store endpoint are assigned to that store, and the in-store password flow only matches customers of that store.
  
  Implement the `addStore`, `removeStore` and `setStores` customer update actions, which re-validate email uniqueness for any store scope the customer newly enters (including becoming a global customer again).
  
  Store resource identifiers are now validated by `key` as well as by `id`, so referencing a non-existent store in a draft returns a 400 `ReferencedResourceNotFound` error instead of silently passing through. This also fixes `getStoreKeyReference`, which previously always failed for `id`-based references.
  
  In-store endpoints (`/{projectKey}/in-store/key={storeKey}/...`) now return a 404 `ResourceNotFound` when the store in the path does not exist, matching commercetools.

- [#439](https://github.com/labd/commercetools-node-mock/pull/439) [`b120400`](https://github.com/labd/commercetools-node-mock/commit/b12040025171759064d9a8655eaefc52a0cbd920) Thanks [@jsm1t](https://github.com/jsm1t)! - Support the infix `not in` operator in query predicates.
  
  A predicate such as `custom(fields(externalOrderType not in :hiddenOrderTypes))`
  failed with `Unexpected token: not`, because `not` was only understood as a
  prefix (`not (...)`). Real commercetools documents `age not in (42, 43, 44)` as
  a membership check, so `not in` now matches every resource that `in` would not.
  
  The prefix `not (...)` form also forwards query variables to the negated
  expression now, so `not (field in :values)` no longer ignores `:values`.

## 5.0.0-beta.3

### Patch Changes

- [#439](https://github.com/labd/commercetools-node-mock/pull/439) [`b120400`](https://github.com/labd/commercetools-node-mock/commit/b12040025171759064d9a8655eaefc52a0cbd920) Thanks [@jsm1t](https://github.com/jsm1t)! - Support the infix `not in` operator in query predicates.
  
  A predicate such as `custom(fields(externalOrderType not in :hiddenOrderTypes))`
  failed with `Unexpected token: not`, because `not` was only understood as a
  prefix (`not (...)`). Real commercetools documents `age not in (42, 43, 44)` as
  a membership check, so `not in` now matches every resource that `in` would not.
  
  The prefix `not (...)` form also forwards query variables to the negated
  expression now, so `not (field in :values)` no longer ignores `:values`.

## 5.0.0-beta.2

### Patch Changes

- [#436](https://github.com/labd/commercetools-node-mock/pull/436) [`8a8a282`](https://github.com/labd/commercetools-node-mock/commit/8a8a282d59094aec509650066cae97695f8f9be2) Thanks [@jsm1t](https://github.com/jsm1t)! - Fix `contains any` / `contains all` throwing on resources where the field is not
  set.
  
  The handler rejected any non-array value, so a predicate such as
  `custom(fields(orderNumbers contains any ("R-123")))` raised
  `The field 'orderNumbers' does not support this expression.` as soon as one
  resource in the collection lacked the field — failing the entire query rather
  than filtering that resource out. Real commercetools treats an unset set as
  having no members, so it simply does not match.
  
  An unset (`undefined` or `null`) field now evaluates to `false`. A field that is
  present but is not a set still raises a `PredicateError`, since that is a
  genuine type mismatch.

## 5.0.0-beta.1

### Minor Changes

- [#435](https://github.com/labd/commercetools-node-mock/pull/435) [`7a33c6b`](https://github.com/labd/commercetools-node-mock/commit/7a33c6b3ad6de5c3b519e4fb7c9666c47ce44cec) Thanks [@robertmoelker](https://github.com/robertmoelker)! - Support custom fields on addresses. `BaseAddress` is polymorphic between read and write, so address drafts can carry a `custom` field holding a `CustomFieldsDraft`. Drafts and update actions carrying such an address (customer, business unit, cart, order and channel) now resolve it to `CustomFields` against the referenced type, returning a 400 `ReferencedResourceNotFound` when the type does not exist. In strict mode the generated draft schemas accept and validate `custom` on an address.
  
  Customer and business unit creation, and the `addAddress` customer action, now go through the shared `createAddress` helper, which means the address `country` field is enforced there as well.

- [#430](https://github.com/labd/commercetools-node-mock/pull/430) [`2e8ae39`](https://github.com/labd/commercetools-node-mock/commit/2e8ae39d3090c677bde0252bb4b4438aca0d2e72) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Persist `expansionPaths`, `dependencies` and `additionalContext` when creating
  an API Extension.
  
  The Extension repository only copied `key`, `timeoutInMs`, `destination` and
  `triggers` out of the draft, so the three fields added by the 2026-03-12 API
  release were silently dropped on create. `POST /{projectKey}/extensions` with
  `expansionPaths` returned an extension without them, which made it look like
  the field was rejected. The `setExpansionPaths`, `setDependencies` and
  `setAdditionalContext` update actions were already implemented, so only the
  create path was affected.
  
  `dependencies` are now resolved through the storage layer like every other
  resource identifier, so they can be given by `key` as well as by `id` (on both
  create and `setDependencies`, which previously assumed `id` was set) and an
  unknown dependency returns a `ReferencedResourceNotFound` error instead of a
  reference with `id: undefined`.

### Patch Changes

- [#433](https://github.com/labd/commercetools-node-mock/pull/433) [`74adf7c`](https://github.com/labd/commercetools-node-mock/commit/74adf7c49052ffea5807b5aa671303d1ad419663) Thanks [@robertmoelker](https://github.com/robertmoelker)! - Update astro (docs) to v7.* for security reasons

- [#432](https://github.com/labd/commercetools-node-mock/pull/432) [`756eb56`](https://github.com/labd/commercetools-node-mock/commit/756eb56ee0181719c55537e90cf84d9db25087ea) Thanks [@robertmoelker](https://github.com/robertmoelker)! - Enforce BusinessUnit key uniqueness within a project. Creating a business unit with a key that is already taken now returns a 400 `DuplicateField` error on the `key` field instead of silently storing a second unit under the same key.

- [#432](https://github.com/labd/commercetools-node-mock/pull/432) [`756eb56`](https://github.com/labd/commercetools-node-mock/commit/756eb56ee0181719c55537e90cf84d9db25087ea) Thanks [@robertmoelker](https://github.com/robertmoelker)! - `clear()` now also resets the auth store. Tokens issued before a `clear()` used to stay valid and keep resolving to customers and anonymous sessions that no longer existed, leaking identity between tests. Tests that issue a token (for example through `customerSession`) must do so after each `clear()`.

- [#434](https://github.com/labd/commercetools-node-mock/pull/434) [`cb56f14`](https://github.com/labd/commercetools-node-mock/commit/cb56f14e0686e6d7dba0e7c1ec0d889506387283) Thanks [@robertmoelker](https://github.com/robertmoelker)! - Scope customer email uniqueness to the stores a customer is assigned to. The same email can now be used in different stores, matching commercetools behaviour. Customers created through an in-store endpoint are assigned to that store, and the in-store password flow only matches customers of that store.
  
  Implement the `addStore`, `removeStore` and `setStores` customer update actions, which re-validate email uniqueness for any store scope the customer newly enters (including becoming a global customer again).
  
  Store resource identifiers are now validated by `key` as well as by `id`, so referencing a non-existent store in a draft returns a 400 `ReferencedResourceNotFound` error instead of silently passing through. This also fixes `getStoreKeyReference`, which previously always failed for `id`-based references.
  
  In-store endpoints (`/{projectKey}/in-store/key={storeKey}/...`) now return a 404 `ResourceNotFound` when the store in the path does not exist, matching commercetools.

## 5.0.0-beta.0

### Major Changes

- [#428](https://github.com/labd/commercetools-node-mock/pull/428) [`28773de`](https://github.com/labd/commercetools-node-mock/commit/28773de9b2fd92eedc7504fb26a548b650e35412) Thanks [@korsvanloon](https://github.com/korsvanloon)! - Scope the `/me` and `as-associate` endpoints to the caller, and fail closed.
  
  **This is a breaking change.** Both scopes used to answer from the whole
  collection: `/me/orders/{id}` returned any order, and an associate-scoped
  request accepted any `associateId` and ignored the business unit in the path.
  A test asserting that a shopper cannot read someone else's order, or that an
  associate cannot see a colleague's cart, passed whether or not the code under
  test actually scoped its request.
  
  **`/me`** now answers for the customer or anonymous session the bearer token was
  issued for, and returns `403 insufficient_scope` without one. A resource
  belonging to someone else is `404`, not a leak. Resources created through `/me`
  are stamped with the caller.
  
  **`as-associate`** resolves the associate named in the path against the business
  unit named in the path, collects the permissions of their AssociateRoles, and
  enforces all 47 of them. `My` means the resource's customer is the acting
  associate; `Others` means a different customer in the same business unit. A list
  request with only the `My` permission is narrowed rather than refused; anything
  else missing returns `403 AssociateMissingPermission` carrying the permissions
  that would have sufficed. A resource of another business unit is `404`.
  
  **Migrating.** Tests that call these endpoints now need to say who is calling.
  A new `@labdigital/commercetools-mock/testing` entrypoint exports
  `customerSession`, `loginCustomer` and `anonymousSession` for `/me`, and
  `createAssociateScope` for the associate scope, which seeds the customer,
  associate role and business unit in one call.
  
  Identity resolution no longer depends on `enableAuthentication`: the mock always
  reads the identity from a token it issued, so scoping works without turning
  authentication on.
  
  Also in this change, because the scopes are unusable without them:
  
  - `POST /oauth/{projectKey}/anonymous/token` honours a supplied `anonymous_id`
    instead of always generating one.
  - `PaymentDraft.customer` and `anonymousId` are stored.
  - An order and a quote request created from a cart carry the cart's
    `businessUnit`.
  - `GET /me/active-cart` answers for the caller instead of returning the first
    active cart in the project.

## 4.4.0

### Minor Changes

- [#420](https://github.com/labd/commercetools-node-mock/pull/420) [`7cc9e2f`](https://github.com/labd/commercetools-node-mock/commit/7cc9e2f46dd7c9a18c55f3eaae87a9286ff2ce28) Thanks [@korsvanloon](https://github.com/korsvanloon)! - Add the associate-scoped quote routes.
  
  The associate scope covered quote requests but not quotes, so any
  `.asAssociate().…​.quotes()` read returned a 404 and the correct way to read a
  colleague's quote was the one path that could not be tested. The service
  registers what commercetools documents for associate quotes — query, get by id,
  get by key, update by id and update by key — and no create or delete route,
  since quotes are created by the seller.

- [#418](https://github.com/labd/commercetools-node-mock/pull/418) [`f5b71dd`](https://github.com/labd/commercetools-node-mock/commit/f5b71dddc100baec86e16c9e2ff28a1c1c5af990) Thanks [@korsvanloon](https://github.com/korsvanloon)! - Support the `addPayment` and `removePayment` update actions on carts, and
  `removePayment` on orders.
  
  `addPayment` existed only on the order handler, so the payment-first checkout
  flow — attach the payment to the cart, then create the order from the provider
  callback — could not be exercised against the mock. Because carts and `/me`
  carts share a repository, both scopes get the actions. `removePayment` was
  missing on carts and orders alike and is the natural pair.

- [#419](https://github.com/labd/commercetools-node-mock/pull/419) [`f5bfb3a`](https://github.com/labd/commercetools-node-mock/commit/f5bfb3a43aa3d53484739173b3b6dfc7ba67bf03) Thanks [@korsvanloon](https://github.com/korsvanloon)! - Support the `freezeCart` and `unfreezeCart` update actions on carts.
  
  `cartState: "Frozen"` was unreachable, so a checkout that freezes a cart while a
  payment is in flight could not be exercised — and, worse, a test asserting that
  a code path left the cart alone passed whether or not the guard existed.
  
  `freezeCart` requires the cart to be `Active` and `unfreezeCart` requires it to
  be `Frozen`; both raise `InvalidOperation` otherwise. While a cart is frozen,
  update actions that would change what it costs are rejected with
  `InvalidOperation`, matching the documented purpose of freezing. Actions that
  leave the price alone (`setCustomerEmail`, `setCustomField`, addresses, …) are
  still applied, and `unfreezeCart` earlier in the same action list lifts the
  restriction for the actions that follow it.

- [#422](https://github.com/labd/commercetools-node-mock/pull/422) [`3926536`](https://github.com/labd/commercetools-node-mock/commit/392653697b842fe8882d2457fdd3508e9b8afa48) Thanks [@korsvanloon](https://github.com/korsvanloon)! - Model `purchaseOrderNumber` on carts: store it from `CartDraft` and support the
  `setPurchaseOrderNumber` update action.
  
  B2B checkout captures the buyer's purchase order number on the cart before the
  order exists, but the mock dropped the draft field and rejected the action, so
  that write path had no coverage available. The cart's `purchaseOrderNumber` now
  also carries through to an order created from it, the way it does on
  commercetools.

- [#427](https://github.com/labd/commercetools-node-mock/pull/427) [`a1707d0`](https://github.com/labd/commercetools-node-mock/commit/a1707d012fd348844dc3b77e8f18b8c4918f8ace) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Generate real discriminated unions for small unions in the draft schemas.
  
  The generator collected the variants of a discriminated union as dependencies
  but then emitted only the flattened base shape, so `business-unit.ts` imported
  `CompanyDraftSchema` and `DivisionDraftSchema` without ever referencing them —
  `pnpm generate:schemas` produced a file biome rejected as having unused imports.
  
  Unions with five or fewer variants are now emitted as
  `z.discriminatedUnion(...)`, and each variant gets a literal discriminator
  property instead of the shared enum. This validates what the flattened shape
  could not: in strict mode a `Division` business unit without `parentUnit` is now
  a 400 `parentUnit: Missing required value` rather than a 500, and an unknown
  `unitType` reports the valid discriminator values. The same applies to cart
  discount values, product discount values, extension destinations, shipping rate
  input drafts and tiers, recurrence policy schedules, recurring order scopes,
  delivery formats and HTTP destination authentication.
  
  Larger unions (`AttributeType`, `FieldType`, `StagedOrderUpdateAction`,
  `Reference` and friends) still flatten, as enumerating dozens of variants adds
  little validation value.

- [#427](https://github.com/labd/commercetools-node-mock/pull/427) [`8e3cdda`](https://github.com/labd/commercetools-node-mock/commit/8e3cdda4eaa17f4e127483e33fbc1bd9b4134324) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Only mount resources under `/{projectKey}/in-store/key={storeKey}` that
  commercetools actually exposes there.
  
  The in-store prefix reused the project plugin wholesale, so all ~40 resource
  families got an in-store twin while the API documents in-store endpoints for 18.
  Requests like `POST /{projectKey}/in-store/key={storeKey}/extensions` returned
  201 from the mock and 404 from commercetools, which is the wrong direction for a
  mock to be wrong in: it let tests pass against calls that fail in production.
  
  In-store now serves business units, cart discounts, carts, customers, discount
  codes, `me/*`, orders, product projections, products, quote requests, quotes,
  shipping methods, shopping lists and staged quotes. Everything else under that
  prefix — including the project endpoint itself — now returns 404, as it does on
  the real API. Project-level routes are unchanged.
  
  This also cuts the router from 1408 route entries to 945, so building the
  Fastify instance is roughly 40% faster.

- [#423](https://github.com/labd/commercetools-node-mock/pull/423) [`2ae98b3`](https://github.com/labd/commercetools-node-mock/commit/2ae98b398d4cc9217f905fcf770cd30db04d3dda) Thanks [@korsvanloon](https://github.com/korsvanloon)! - Support the `addParcelToDelivery` update action on orders.
  
  Parcels could only be supplied inline through `addDelivery`, so adding one to a
  delivery that already exists — which is what happens when a shipment is handed
  over in parts — had no route. The action accepts either `deliveryId` or
  `deliveryKey`, and rejects an unknown delivery instead of quietly doing nothing.

- [#421](https://github.com/labd/commercetools-node-mock/pull/421) [`c131aae`](https://github.com/labd/commercetools-node-mock/commit/c131aae414c19d5abd88b38f051997d4a2e769e9) Thanks [@korsvanloon](https://github.com/korsvanloon)! - Support creating an order from a quote, on `POST /{projectKey}/orders/quotes`
  and `POST /{projectKey}/me/orders/quotes`.
  
  Turning a quote into an order is the endpoint of the B2B quote flow and was the
  one step that could not be exercised. The guards around it are modelled too,
  since those are what a consumer wants to assert: the quote must be `Pending`
  and not past its `validTo`, a stale `version` raises `ConcurrentModification`,
  and `quoteStateToAccepted: true` moves the quote to `Accepted` as part of
  creating the order. The order carries the quote's line items and prices —
  nothing is re-priced — and references the quote it came from with
  `origin: "Quote"`.

- [#427](https://github.com/labd/commercetools-node-mock/pull/427) [`af0cf4f`](https://github.com/labd/commercetools-node-mock/commit/af0cf4f428095fd0a250f56bd17e743be677ff04) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Update dependencies and adapt to `@commercetools/platform-sdk` 9.4.0.
  
  The SDK now requires `stores` on `ShippingMethod` and `DiscountCode` and
  `inventory` on `Project`, so those are modelled and returned. It also adds
  update actions the mock did not implement: `addStore`, `removeStore` and
  `setStores` on shipping methods, and `setAdditionalContext`, `setDependencies`
  and `setExpansionPaths` on extensions.
  
  `basic-auth` 3.0.0 is ESM-only and dropped its default export, which broke every
  OAuth token request; the import is now a named one.

- [#424](https://github.com/labd/commercetools-node-mock/pull/424) [`0a36033`](https://github.com/labd/commercetools-node-mock/commit/0a360332b1d63924aa87cfc0a9df10fb30286137) Thanks [@korsvanloon](https://github.com/korsvanloon)! - Map the remaining `PriceDraft` fields when creating prices.
  
  `priceFromDraft` only carried `key`, `country`, `value` and `channel`, so
  `customerGroup`, `validFrom`, `validUntil`, `discounted`, `tiers`, `custom` and
  `recurrencePolicy` were silently dropped — a price created with a customer group
  read back without one, which makes customer-group price selection untestable.
  
  The order import used a second, even smaller mapping (`createPrice`, which kept
  only the value). Both paths now go through `priceFromDraft`.

- [#425](https://github.com/labd/commercetools-node-mock/pull/425) [`06dbd1b`](https://github.com/labd/commercetools-node-mock/commit/06dbd1b32ae01e35960633c892b3b41fa0871f42) Thanks [@korsvanloon](https://github.com/korsvanloon)! - Implement the product-projection suggest endpoint,
  `GET /{projectKey}/product-projections/suggest`.
  
  Suggestions come from the products' `searchKeywords` for each requested locale.
  Matching is a case-insensitive prefix match on the keyword's tokens, so a
  keyword only matches mid-word when it carries a `whitespace` or `custom`
  `suggestTokenizer` — the same rule as commercetools. `fuzzy` allows edits up to
  `fuzzyLevel`, defaulting to the level commercetools derives from the length of
  the search term, and `staged` and `limit` are honoured. A request without a
  `searchKeywords.{language}` parameter is rejected with `InvalidInput`.
  
  No search dependency was added; the matching is a few lines in the repository.

- [#409](https://github.com/labd/commercetools-node-mock/pull/409) [`2a84115`](https://github.com/labd/commercetools-node-mock/commit/2a84115d8475de35164d52cde5edb66c68122367) Thanks [@korsvanloon](https://github.com/korsvanloon)! - Support the `changeQuoteRequestState` update action on quote requests.
  
  The quote-request update handler implemented `setCustomField`, `setCustomType`
  and `transitionState`, but not `changeQuoteRequestState` — so a buyer
  cancelling a quote request, which maps to that action, could not be exercised
  against the mock. `transitionState` is not a substitute: it moves a quote
  request through a custom State machine, while `changeQuoteRequestState` sets
  the built-in `quoteRequestState` enum.

### Patch Changes

- [#421](https://github.com/labd/commercetools-node-mock/pull/421) [`c131aae`](https://github.com/labd/commercetools-node-mock/commit/c131aae414c19d5abd88b38f051997d4a2e769e9) Thanks [@korsvanloon](https://github.com/korsvanloon)! - Regenerate the zod draft schemas from the current commercetools OpenAPI spec.
  
  Picks up optional fields added upstream since the last run — extension
  dependencies, expansion paths and additional context, inventory entry stock
  levels and reservation expiry, shipping method stores and carrier, store
  storefront URLs — plus the `reservation` and `variant` reference type ids and
  the `ReserveOnCart` inventory mode.

- [#417](https://github.com/labd/commercetools-node-mock/pull/417) [`aea0410`](https://github.com/labd/commercetools-node-mock/commit/aea0410b658ffc58c0e74246e57e56a0fbf76763) Thanks [@korsvanloon](https://github.com/korsvanloon)! - Fix query predicates where a parenthesized group is followed by another clause.
  
  The `(` nud did not consume its closing parenthesis, so the outer parse loop
  stopped on it and everything after the group was silently dropped:
  `(status="OPEN" or status="OVERDUE") and dueDate < "..."` was evaluated as just
  the group, quietly widening a filter that should narrow. The same applied to
  `in (...)`, `contains all/any (...)` and `nested(...)` groups followed by a
  clause.
  
  A predicate that cannot be consumed completely now raises a `PredicateError`
  instead of matching against a partially parsed expression, so an unsupported or
  malformed predicate surfaces at the point of use rather than returning the whole
  collection.

## 4.3.1

### Patch Changes

- [#407](https://github.com/labd/commercetools-node-mock/pull/407) [`f994ceb`](https://github.com/labd/commercetools-node-mock/commit/f994ceb153ea4e9914a19e0f9f528a6c5d85edc7) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Apply `sort` on `/product-projections` too.

  `ProductProjectionRepository.query()` does not go through
  `AbstractStorage.query()` — it transforms products itself, then filters, expands
  and slices — so it did not pick up the `sort` support added in 4.3.0, even though
  `ProductProjectionQueryParams` declares the parameter.

  That left the endpoint most likely to be walked with a cursor
  (`sort: "id asc"` with `where: 'id > "<last>"'`) still returning products in
  insertion order, so such a walk skipped products against the mock while being
  correct against the real API.

## 4.3.0

### Minor Changes

- [#405](https://github.com/labd/commercetools-node-mock/pull/405) [`c512dd2`](https://github.com/labd/commercetools-node-mock/commit/c512dd20efe28b89e092ede0fa86e3d42318404f) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Apply the `sort` query parameter.

  `sort` was accepted and typed but never applied, so `query()` returned resources
  in insertion order. Cursor-based paging — `sort: "id asc"` with
  `where: 'id > "<last>"'`, which is how consumers walk a large collection — quietly
  skipped resources against the mock while being correct against the real API.

  Supports `field`, `field asc` and `field desc`, dot-separated paths
  (`name.en-GB`), and several clauses passed as an array. Numbers compare
  numerically; everything else compares as a string, which orders ISO timestamps
  correctly. Strings use `<`/`>` rather than a locale-aware comparison so that
  sorting and the `where` predicate agree on the ordering — without that, a cursor
  can step over resources. A missing value counts as larger than any present one,
  so it sorts last ascending and first descending. Sorting is applied before
  `offset`/`limit`, and is stable.

## 4.2.0

### Minor Changes

- [#399](https://github.com/labd/commercetools-node-mock/pull/399) [`5c3f279`](https://github.com/labd/commercetools-node-mock/commit/5c3f2793789a7c31b3c9b862ea334457b2e74930) Thanks [@jsm1t](https://github.com/jsm1t)! - Support categoriesSubTree as field in Product Search

### Patch Changes

- [#399](https://github.com/labd/commercetools-node-mock/pull/399) [`5c3f279`](https://github.com/labd/commercetools-node-mock/commit/5c3f2793789a7c31b3c9b862ea334457b2e74930) Thanks [@jsm1t](https://github.com/jsm1t)! - Parse Product Search not expressions values as array, instead of object

- [#404](https://github.com/labd/commercetools-node-mock/pull/404) [`a359e8b`](https://github.com/labd/commercetools-node-mock/commit/a359e8bb8e2c3ca8e0e5f106f0a4d3d48c0e3aa1) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Include the product-level references and meta fields on product projections.

  `taxCategory`, `state`, `priceMode`, `metaTitle`, `metaKeywords` and
  `searchKeywords` were dropped when a product was transformed into a
  `ProductProjection`, even though the product resource stored them. They are now
  carried through by both the product projection and product search endpoints, so
  `expand=taxCategory` resolves and code that reads a projection's tax category —
  to compute net/gross prices, for instance — can be tested against the mock.

  Note that `searchKeywords` is non-optional on `ProductProjection`, so a
  projection now always carries it (defaulting to `{}`). Tests that assert a whole
  projection with `toEqual` need it added to their expected object.

## 4.1.0

### Minor Changes

- [#397](https://github.com/labd/commercetools-node-mock/pull/397) [`4e9f673`](https://github.com/labd/commercetools-node-mock/commit/4e9f6739f3f5e48fdc68a43678ecaac6a18504b8) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Add support for `ApprovalFlow`. Exposes the `as-associate` approval-flows routes (list, get by id, update with `approve`/`reject`/`setCustomField`/`setCustomType` actions) and a synthetic top-level `/{projectKey}/approval-flows` POST endpoint with an `approvalFlowDraftFactory` so test fixtures can seed approval flows directly.

- [#397](https://github.com/labd/commercetools-node-mock/pull/397) [`4e9f673`](https://github.com/labd/commercetools-node-mock/commit/4e9f6739f3f5e48fdc68a43678ecaac6a18504b8) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Add support for `ApprovalRule`. Exposes the `as-associate` approval-rules routes (list, create, get/update by id and by key) with full update-action handling (`setApprovers`, `setRequesters`, `setName`, `setDescription`, `setKey`, `setPredicate`, `setStatus`, `setCustomField`, `setCustomType`). Adds a synthetic top-level `/{projectKey}/approval-rules` endpoint and an `approvalRuleDraftFactory` for test fixtures. Also renames the as-associate route param `:businessUnitId` to `:businessUnitKey` to match the value it actually captures.

## 4.0.0

### Major Changes

- [`8f9310d`](https://github.com/labd/commercetools-node-mock/commit/8f9310dae810e7daef20d21ba6f0e14bd995048f) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Declare `msw` as a peer dependency (`^2.14.6`) instead of a bundled runtime dependency. The mock creates msw request handlers (via `ctMock`) that consumers register into their own `setupServer`, so the handler factory and the consumer's server must resolve to a single shared msw instance. Bundling msw as a direct dependency allowed package managers to install a second, isolated copy whenever the consumer pinned a different msw version — handlers created by one copy then silently fail to match requests intercepted by the other (e.g. the `/oauth/*` token handler no longer matching `/oauth/token`).

  **Migration:** add `msw` (`^2.14.6` or newer) to your own dependencies. Most consumers already depend on msw for their test setup.

## 3.2.0

### Minor Changes

- [#394](https://github.com/labd/commercetools-node-mock/pull/394) [`57adbff`](https://github.com/labd/commercetools-node-mock/commit/57adbff9222b9dc8a64833e9a1403f630b5385df) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Declare `@commercetools/platform-sdk` as a peer dependency (`>=8.25.0`) instead of a dev-only dependency. The published type declarations reference the SDK's types, so consumers using TypeScript need it installed to resolve them. Make sure `@commercetools/platform-sdk` is present in your project (most consumers already have it).

## 3.1.0

### Minor Changes

- [#392](https://github.com/labd/commercetools-node-mock/pull/392) [`66aa543`](https://github.com/labd/commercetools-node-mock/commit/66aa543b1ec840e446ee670611caf20a63f6d4b8) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Add support for the `asAssociate` business-units endpoint.

## 3.0.0

### Major Changes

- [#377](https://github.com/labd/commercetools-node-mock/pull/377) [`48ca265`](https://github.com/labd/commercetools-node-mock/commit/48ca2656ddde72f9996abdd5c652d2a187a86df4) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Make the storage engine async to support pluggable persistent storage backends (e.g., SQLite, PostgreSQL). All `AbstractStorage` methods now return Promises. This is a breaking change for users who call `ctMock.project().unsafeAdd()`, `ctMock.project().get()`, or `ctMock.clear()` — these methods are now async and must be awaited.

  ### Breaking changes

  - `ctMock.project().unsafeAdd(type, resource)` is now async — use `await ctMock.project().unsafeAdd(type, resource)`
  - `ctMock.project().get(type, id)` is now async — use `await ctMock.project().get(type, id)`
  - `ctMock.clear()` is now async — use `await ctMock.clear()`

  ### New features

  - `AbstractStorage` and `InMemoryStorage` are now exported from the package, allowing custom storage backend implementations
  - New `storage` option on `CommercetoolsMockOptions` to inject a custom storage backend

- [#377](https://github.com/labd/commercetools-node-mock/pull/377) [`50bcd7d`](https://github.com/labd/commercetools-node-mock/commit/50bcd7defba1eecd5be045a4c2fd315a71ec7811) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Replace the internal HTTP server with Fastify. The standalone mock server now uses Fastify for routing and request handling, improving performance and maintainability.

- [#377](https://github.com/labd/commercetools-node-mock/pull/377) [`ba62b38`](https://github.com/labd/commercetools-node-mock/commit/ba62b38cb5bfb5feb829569275848b9ff8952c4e) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Remove deprecated `start()`, `stop()`, and `add()` methods. Use `registerHandlers()` to bind to an msw server and `unsafeAdd()` for adding resources directly.

### Minor Changes

- [#377](https://github.com/labd/commercetools-node-mock/pull/377) [`50bcd7d`](https://github.com/labd/commercetools-node-mock/commit/50bcd7defba1eecd5be045a4c2fd315a71ec7811) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add `createdBy` and `lastModifiedBy` fields to all resources, reflecting the client credentials used when creating or updating them.

- [#377](https://github.com/labd/commercetools-node-mock/pull/377) [`5056e4a`](https://github.com/labd/commercetools-node-mock/commit/5056e4aa75525d5385516e0cf97d84c79a3887d2) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add draft validation for resource creation when strict mode is enabled. Generated Zod schemas validate incoming request bodies against the commercetools API spec before passing them to repositories.

- [#377](https://github.com/labd/commercetools-node-mock/pull/377) [`35bd4ca`](https://github.com/labd/commercetools-node-mock/commit/35bd4cae1c6a489d4c8bf4bced4a6f2cbbc7e102) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add `SQLiteStorage` backend using Node.js built-in `node:sqlite` module (available since v22.5.0). This provides a persistent storage option that stores data in a SQLite database file while maintaining full compatibility with the existing in-memory backend.

  `SQLiteStorage` is available as a separate entry point to avoid breaking compatibility with Node.js < 22.5.0:

  ### Usage

  ```typescript
  import { CommercetoolsMock } from "@labdigital/commercetools-mock";
  import { SQLiteStorage } from "@labdigital/commercetools-mock/sqlite";

  // File-based persistent storage
  const storage = new SQLiteStorage({ filename: "my-mock.db" });
  const ctMock = new CommercetoolsMock({ storage });

  // In-memory SQLite (useful for tests)
  const storage = new SQLiteStorage({ filename: ":memory:" });
  ```

  ### New exports

  - `@labdigital/commercetools-mock/sqlite` — Separate entry point exporting `SQLiteStorage` and `SQLiteStorageOptions`

- [#388](https://github.com/labd/commercetools-node-mock/pull/388) [`f053fb9`](https://github.com/labd/commercetools-node-mock/commit/f053fb9106128719dc1088634bf1fc02ffe80296) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Add support for `External` and `ExternalAmount` tax modes on carts.

  ### New behavior

  - **`External` tax mode** — `LineItem`, `CustomLineItem`, and shipping methods can now carry an `externalTaxRate`:
    - `createCart` honors `LineItemDraft.externalTaxRate`, `CustomLineItemDraft.externalTaxRate`, and `CartDraft.externalTaxRateForShippingMethod`.
    - `addLineItem`, `addCustomLineItem`, and `setShippingMethod`/`setCustomShippingMethod` accept `externalTaxRate`.
    - New update actions: `setLineItemTaxRate`, `setCustomLineItemTaxRate`, `setShippingMethodTaxRate`.
  - **`ExternalAmount` tax mode** — explicit gross amounts can be supplied per item and at the cart level:
    - New update actions: `setLineItemTaxAmount`, `setCustomLineItemTaxAmount`, `setShippingMethodTaxAmount`, `setCartTotalTax`.
    - In this mode the cart's `taxedPrice` is whatever `setCartTotalTax` last set; it is no longer aggregated from line items. `taxedShippingPrice` continues to mirror `shippingInfo.taxedPrice`.
  - All tax calculations now respect `cart.taxRoundingMode` (`HalfEven` / `HalfUp` / `HalfDown`) instead of always using `Math.round`.

  ### Cart total recomputation after update actions

  `CartUpdateHandler.apply` now recomputes `cart.taxedPrice` and `cart.taxedShippingPrice` after every update batch (except in `ExternalAmount` mode, where the cart total is authoritative via `setCartTotalTax`).

  This fixes a pre-existing latent bug: previously these fields were only computed once during `create()` and were never refreshed after update actions, so e.g. running `setShippingMethod` after cart creation would leave the cart-level aggregate stale. It didn't show up before because `LineItem.taxedPrice` was never populated in any mode, so the aggregate had no contributors that could drift. With the new tax-mode work, line items and custom line items now actually carry `taxedPrice`, which made the gap observable and required fixing.

- [#379](https://github.com/labd/commercetools-node-mock/pull/379) [`90d3287`](https://github.com/labd/commercetools-node-mock/commit/90d3287d7e439d58afe937571cf7a8fa26cf4ed7) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Unify logging to use Pino (via Fastify's built-in logger) instead of
  console.error. Add support for passing a custom Pino logger instance via the
  new `logger` option on `CommercetoolsMockOptions`. The standalone server now
  uses pino-pretty for human-readable output.

### Patch Changes

- [#377](https://github.com/labd/commercetools-node-mock/pull/377) [`16dc10e`](https://github.com/labd/commercetools-node-mock/commit/16dc10e7122e26d20cf04318251fcf1ab9aca62f) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add setKey, changeName, and changeDescription update actions for product types

- [`708b7b3`](https://github.com/labd/commercetools-node-mock/commit/708b7b3f4d5f687ec42ea8eb6d582d01ecaa7d66) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Update dependencies

- [#377](https://github.com/labd/commercetools-node-mock/pull/377) [`50bcd7d`](https://github.com/labd/commercetools-node-mock/commit/50bcd7defba1eecd5be045a4c2fd315a71ec7811) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Fix cart discount code handling based on review feedback from PR [#360](https://github.com/labd/commercetools-node-mock/issues/360).

- [#379](https://github.com/labd/commercetools-node-mock/pull/379) [`5f269f2`](https://github.com/labd/commercetools-node-mock/commit/5f269f2397cb050cfedd7a59eb77f5b05b2c2b0f) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Fix creating categories with a parent specified by key instead of id. Previously, only the `id` field was used when storing the parent reference, causing a "ResourceIdentifier requires an 'id' xor a 'key'" error when the parent was specified by key.

- [#379](https://github.com/labd/commercetools-node-mock/pull/379) [`c8511f9`](https://github.com/labd/commercetools-node-mock/commit/c8511f9e2469e07a18c287ba4a4687356c9ef64e) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Fix Fastify rejecting DELETE requests with an empty JSON body by adding a custom content-type parser that tolerates empty bodies.

- [`3ef1b3f`](https://github.com/labd/commercetools-node-mock/commit/3ef1b3f51dc45d12db5cda1411b3622fec244a50) Thanks [@mvantellingen](https://github.com/mvantellingen)! - return type `AnyHandler[]` for the `.getHandlers()` call

- [#379](https://github.com/labd/commercetools-node-mock/pull/379) [`7dc5dcc`](https://github.com/labd/commercetools-node-mock/commit/7dc5dcc1f2195c3b6830cb822fd7f26fb5bad96e) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Route all error responses through the central error handler by converting direct
  `reply.status(4xx).send()` calls to throw `CommercetoolsError` instead. This
  ensures all error responses are logged when the `silent` option is set to `false`
  and provides consistent error response bodies with `statusCode`, `message`, and
  `errors` fields.

- [#381](https://github.com/labd/commercetools-node-mock/pull/381) [`2d16f79`](https://github.com/labd/commercetools-node-mock/commit/2d16f79f24a12a84a87f1cc7e73ba6bb650d6c4c) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Made generated optional fields nullish instead of optional, as the commercetools API also accepts null as input and treats it as empty, but the mock explicitly expects undefined

- [#383](https://github.com/labd/commercetools-node-mock/pull/383) [`11acea0`](https://github.com/labd/commercetools-node-mock/commit/11acea0e61ba18ae8a06cf1fac40c5514059503c) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Add experimental, opt-in SQLite storage enabled via the EXPERIMENTAL_SQLITE_STORAGE environment variable

- [#379](https://github.com/labd/commercetools-node-mock/pull/379) [`1e9b331`](https://github.com/labd/commercetools-node-mock/commit/1e9b331204ee212d5cf2238c56249db1b0d668be) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Optimize custom object lookups by container and key from O(n) to O(1):

  - Add a secondary in-memory index (container+key -> id) in InMemoryStorage, maintained on add/delete
  - Add a `json_extract` expression index in SQLiteStorage for direct SQL lookup instead of loading all rows
  - Replace the full-scan `all()` + `find()` in `CustomObjectRepository.getWithContainerAndKey()` with the new indexed lookup

- [#379](https://github.com/labd/commercetools-node-mock/pull/379) [`b573a84`](https://github.com/labd/commercetools-node-mock/commit/b573a8487d22105cfe297503e4ab72a4da7da307) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Improve resource creation performance, especially noticeable with SQLite storage and large numbers of resources:

  - Eliminate redundant re-fetch after inserting a resource in both SQLite and InMemory storage backends
  - Cache known project keys in SQLite storage to skip repeated INSERT+SELECT on the projects table
  - Avoid double-fetching the resource in the service POST handler by reusing the already-created resource instead of re-fetching from storage

- [#379](https://github.com/labd/commercetools-node-mock/pull/379) [`1e9b331`](https://github.com/labd/commercetools-node-mock/commit/1e9b331204ee212d5cf2238c56249db1b0d668be) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Fix performance degradation with large datasets (40k+ resources) in SQLite storage:

  - Add indexed `container` and `co_key` columns to the SQLite resources table, replacing the O(n) `json_extract`-based custom object lookup with an O(log n) indexed query
  - Include automatic schema migration for existing databases
  - Add `count()` method to storage backends, enabling fast O(1) existence checks
  - Short-circuit review statistics calculation when no reviews exist, avoiding a full table scan on every product creation/retrieval

- [#381](https://github.com/labd/commercetools-node-mock/pull/381) [`2d16f79`](https://github.com/labd/commercetools-node-mock/commit/2d16f79f24a12a84a87f1cc7e73ba6bb650d6c4c) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Push multiple docker image tags so we can pin versions if necessary, ignore beta tags for latest

- [#377](https://github.com/labd/commercetools-node-mock/pull/377) [`50bcd7d`](https://github.com/labd/commercetools-node-mock/commit/50bcd7defba1eecd5be045a4c2fd315a71ec7811) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Update project dependencies to their latest compatible versions.

- [#377](https://github.com/labd/commercetools-node-mock/pull/377) [`0b36231`](https://github.com/labd/commercetools-node-mock/commit/0b3623102790ebb4b20398d84ee5438d78f7364d) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Upgrade zod from v3 to v4 and remove zod-validation-error dependency. Validation error messages now use a built-in formatter that produces commercetools-style error details.

- [#385](https://github.com/labd/commercetools-node-mock/pull/385) [`886fd3b`](https://github.com/labd/commercetools-node-mock/commit/886fd3bee79403a4e8c10de3ef41da9e41692ae5) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Allow for deliveries on order import

## 3.0.0-beta.5

### Patch Changes

- [`708b7b3`](https://github.com/labd/commercetools-node-mock/commit/708b7b3f4d5f687ec42ea8eb6d582d01ecaa7d66) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Update dependencies

- [`3ef1b3f`](https://github.com/labd/commercetools-node-mock/commit/3ef1b3f51dc45d12db5cda1411b3622fec244a50) Thanks [@mvantellingen](https://github.com/mvantellingen)! - return type `AnyHandler[]` for the `.getHandlers()` call

## 3.0.0-beta.4

### Minor Changes

- [#388](https://github.com/labd/commercetools-node-mock/pull/388) [`f053fb9`](https://github.com/labd/commercetools-node-mock/commit/f053fb9106128719dc1088634bf1fc02ffe80296) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Add support for `External` and `ExternalAmount` tax modes on carts.

  ### New behavior

  - **`External` tax mode** — `LineItem`, `CustomLineItem`, and shipping methods can now carry an `externalTaxRate`:
    - `createCart` honors `LineItemDraft.externalTaxRate`, `CustomLineItemDraft.externalTaxRate`, and `CartDraft.externalTaxRateForShippingMethod`.
    - `addLineItem`, `addCustomLineItem`, and `setShippingMethod`/`setCustomShippingMethod` accept `externalTaxRate`.
    - New update actions: `setLineItemTaxRate`, `setCustomLineItemTaxRate`, `setShippingMethodTaxRate`.
  - **`ExternalAmount` tax mode** — explicit gross amounts can be supplied per item and at the cart level:
    - New update actions: `setLineItemTaxAmount`, `setCustomLineItemTaxAmount`, `setShippingMethodTaxAmount`, `setCartTotalTax`.
    - In this mode the cart's `taxedPrice` is whatever `setCartTotalTax` last set; it is no longer aggregated from line items. `taxedShippingPrice` continues to mirror `shippingInfo.taxedPrice`.
  - All tax calculations now respect `cart.taxRoundingMode` (`HalfEven` / `HalfUp` / `HalfDown`) instead of always using `Math.round`.

  ### Cart total recomputation after update actions

  `CartUpdateHandler.apply` now recomputes `cart.taxedPrice` and `cart.taxedShippingPrice` after every update batch (except in `ExternalAmount` mode, where the cart total is authoritative via `setCartTotalTax`).

  This fixes a pre-existing latent bug: previously these fields were only computed once during `create()` and were never refreshed after update actions, so e.g. running `setShippingMethod` after cart creation would leave the cart-level aggregate stale. It didn't show up before because `LineItem.taxedPrice` was never populated in any mode, so the aggregate had no contributors that could drift. With the new tax-mode work, line items and custom line items now actually carry `taxedPrice`, which made the gap observable and required fixing.

## 3.0.0-beta.3

### Patch Changes

- [#385](https://github.com/labd/commercetools-node-mock/pull/385) [`886fd3b`](https://github.com/labd/commercetools-node-mock/commit/886fd3bee79403a4e8c10de3ef41da9e41692ae5) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Allow for deliveries on order import

## 3.0.0-beta.2

### Patch Changes

- [#383](https://github.com/labd/commercetools-node-mock/pull/383) [`11acea0`](https://github.com/labd/commercetools-node-mock/commit/11acea0e61ba18ae8a06cf1fac40c5514059503c) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Add experimental, opt-in SQLite storage enabled via the EXPERIMENTAL_SQLITE_STORAGE environment variable

## 3.0.0-beta.1

### Patch Changes

- [#381](https://github.com/labd/commercetools-node-mock/pull/381) [`2d16f79`](https://github.com/labd/commercetools-node-mock/commit/2d16f79f24a12a84a87f1cc7e73ba6bb650d6c4c) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Made generated optional fields nullish instead of optional, as the commercetools API also accepts null as input and treats it as empty, but the mock explicitly expects undefined

- [#381](https://github.com/labd/commercetools-node-mock/pull/381) [`2d16f79`](https://github.com/labd/commercetools-node-mock/commit/2d16f79f24a12a84a87f1cc7e73ba6bb650d6c4c) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Push multiple docker image tags so we can pin versions if necessary, ignore beta tags for latest

## 3.0.0-beta.0

### Major Changes

- [#377](https://github.com/labd/commercetools-node-mock/pull/377) [`48ca265`](https://github.com/labd/commercetools-node-mock/commit/48ca2656ddde72f9996abdd5c652d2a187a86df4) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Make the storage engine async to support pluggable persistent storage backends (e.g., SQLite, PostgreSQL). All `AbstractStorage` methods now return Promises. This is a breaking change for users who call `ctMock.project().unsafeAdd()`, `ctMock.project().get()`, or `ctMock.clear()` — these methods are now async and must be awaited.

  ### Breaking changes

  - `ctMock.project().unsafeAdd(type, resource)` is now async — use `await ctMock.project().unsafeAdd(type, resource)`
  - `ctMock.project().get(type, id)` is now async — use `await ctMock.project().get(type, id)`
  - `ctMock.clear()` is now async — use `await ctMock.clear()`

  ### New features

  - `AbstractStorage` and `InMemoryStorage` are now exported from the package, allowing custom storage backend implementations
  - New `storage` option on `CommercetoolsMockOptions` to inject a custom storage backend

- [#377](https://github.com/labd/commercetools-node-mock/pull/377) [`50bcd7d`](https://github.com/labd/commercetools-node-mock/commit/50bcd7defba1eecd5be045a4c2fd315a71ec7811) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Replace the internal HTTP server with Fastify. The standalone mock server now uses Fastify for routing and request handling, improving performance and maintainability.

- [#377](https://github.com/labd/commercetools-node-mock/pull/377) [`ba62b38`](https://github.com/labd/commercetools-node-mock/commit/ba62b38cb5bfb5feb829569275848b9ff8952c4e) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Remove deprecated `start()`, `stop()`, and `add()` methods. Use `registerHandlers()` to bind to an msw server and `unsafeAdd()` for adding resources directly.

### Minor Changes

- [#377](https://github.com/labd/commercetools-node-mock/pull/377) [`50bcd7d`](https://github.com/labd/commercetools-node-mock/commit/50bcd7defba1eecd5be045a4c2fd315a71ec7811) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add `createdBy` and `lastModifiedBy` fields to all resources, reflecting the client credentials used when creating or updating them.

- [#377](https://github.com/labd/commercetools-node-mock/pull/377) [`5056e4a`](https://github.com/labd/commercetools-node-mock/commit/5056e4aa75525d5385516e0cf97d84c79a3887d2) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add draft validation for resource creation when strict mode is enabled. Generated Zod schemas validate incoming request bodies against the commercetools API spec before passing them to repositories.

- [#377](https://github.com/labd/commercetools-node-mock/pull/377) [`35bd4ca`](https://github.com/labd/commercetools-node-mock/commit/35bd4cae1c6a489d4c8bf4bced4a6f2cbbc7e102) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add `SQLiteStorage` backend using Node.js built-in `node:sqlite` module (available since v22.5.0). This provides a persistent storage option that stores data in a SQLite database file while maintaining full compatibility with the existing in-memory backend.

  `SQLiteStorage` is available as a separate entry point to avoid breaking compatibility with Node.js < 22.5.0:

  ### Usage

  ```typescript
  import { CommercetoolsMock } from "@labdigital/commercetools-mock";
  import { SQLiteStorage } from "@labdigital/commercetools-mock/sqlite";

  // File-based persistent storage
  const storage = new SQLiteStorage({ filename: "my-mock.db" });
  const ctMock = new CommercetoolsMock({ storage });

  // In-memory SQLite (useful for tests)
  const storage = new SQLiteStorage({ filename: ":memory:" });
  ```

  ### New exports

  - `@labdigital/commercetools-mock/sqlite` — Separate entry point exporting `SQLiteStorage` and `SQLiteStorageOptions`

- [#379](https://github.com/labd/commercetools-node-mock/pull/379) [`90d3287`](https://github.com/labd/commercetools-node-mock/commit/90d3287d7e439d58afe937571cf7a8fa26cf4ed7) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Unify logging to use Pino (via Fastify's built-in logger) instead of
  console.error. Add support for passing a custom Pino logger instance via the
  new `logger` option on `CommercetoolsMockOptions`. The standalone server now
  uses pino-pretty for human-readable output.

### Patch Changes

- [#377](https://github.com/labd/commercetools-node-mock/pull/377) [`16dc10e`](https://github.com/labd/commercetools-node-mock/commit/16dc10e7122e26d20cf04318251fcf1ab9aca62f) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add setKey, changeName, and changeDescription update actions for product types

- [#377](https://github.com/labd/commercetools-node-mock/pull/377) [`50bcd7d`](https://github.com/labd/commercetools-node-mock/commit/50bcd7defba1eecd5be045a4c2fd315a71ec7811) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Fix cart discount code handling based on review feedback from PR #360.

- [#379](https://github.com/labd/commercetools-node-mock/pull/379) [`5f269f2`](https://github.com/labd/commercetools-node-mock/commit/5f269f2397cb050cfedd7a59eb77f5b05b2c2b0f) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Fix creating categories with a parent specified by key instead of id. Previously, only the `id` field was used when storing the parent reference, causing a "ResourceIdentifier requires an 'id' xor a 'key'" error when the parent was specified by key.

- [#379](https://github.com/labd/commercetools-node-mock/pull/379) [`c8511f9`](https://github.com/labd/commercetools-node-mock/commit/c8511f9e2469e07a18c287ba4a4687356c9ef64e) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Fix Fastify rejecting DELETE requests with an empty JSON body by adding a custom content-type parser that tolerates empty bodies.

- [#379](https://github.com/labd/commercetools-node-mock/pull/379) [`7dc5dcc`](https://github.com/labd/commercetools-node-mock/commit/7dc5dcc1f2195c3b6830cb822fd7f26fb5bad96e) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Route all error responses through the central error handler by converting direct
  `reply.status(4xx).send()` calls to throw `CommercetoolsError` instead. This
  ensures all error responses are logged when the `silent` option is set to `false`
  and provides consistent error response bodies with `statusCode`, `message`, and
  `errors` fields.

- [#379](https://github.com/labd/commercetools-node-mock/pull/379) [`1e9b331`](https://github.com/labd/commercetools-node-mock/commit/1e9b331204ee212d5cf2238c56249db1b0d668be) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Optimize custom object lookups by container and key from O(n) to O(1):

  - Add a secondary in-memory index (container+key -> id) in InMemoryStorage, maintained on add/delete
  - Add a `json_extract` expression index in SQLiteStorage for direct SQL lookup instead of loading all rows
  - Replace the full-scan `all()` + `find()` in `CustomObjectRepository.getWithContainerAndKey()` with the new indexed lookup

- [#379](https://github.com/labd/commercetools-node-mock/pull/379) [`b573a84`](https://github.com/labd/commercetools-node-mock/commit/b573a8487d22105cfe297503e4ab72a4da7da307) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Improve resource creation performance, especially noticeable with SQLite storage and large numbers of resources:

  - Eliminate redundant re-fetch after inserting a resource in both SQLite and InMemory storage backends
  - Cache known project keys in SQLite storage to skip repeated INSERT+SELECT on the projects table
  - Avoid double-fetching the resource in the service POST handler by reusing the already-created resource instead of re-fetching from storage

- [#379](https://github.com/labd/commercetools-node-mock/pull/379) [`1e9b331`](https://github.com/labd/commercetools-node-mock/commit/1e9b331204ee212d5cf2238c56249db1b0d668be) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Fix performance degradation with large datasets (40k+ resources) in SQLite storage:

  - Add indexed `container` and `co_key` columns to the SQLite resources table, replacing the O(n) `json_extract`-based custom object lookup with an O(log n) indexed query
  - Include automatic schema migration for existing databases
  - Add `count()` method to storage backends, enabling fast O(1) existence checks
  - Short-circuit review statistics calculation when no reviews exist, avoiding a full table scan on every product creation/retrieval

- [#377](https://github.com/labd/commercetools-node-mock/pull/377) [`50bcd7d`](https://github.com/labd/commercetools-node-mock/commit/50bcd7defba1eecd5be045a4c2fd315a71ec7811) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Update project dependencies to their latest compatible versions.

- [#377](https://github.com/labd/commercetools-node-mock/pull/377) [`0b36231`](https://github.com/labd/commercetools-node-mock/commit/0b3623102790ebb4b20398d84ee5438d78f7364d) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Upgrade zod from v3 to v4 and remove zod-validation-error dependency. Validation error messages now use a built-in formatter that produces commercetools-style error details.

## 2.66.0

### Minor Changes

- [#375](https://github.com/labd/commercetools-node-mock/pull/375) [`5cbccde`](https://github.com/labd/commercetools-node-mock/commit/5cbccde6cd0c22a8cd7657e8224f22f6508af244) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - include custom type in Order Return Items

## 2.65.1

### Patch Changes

- [#373](https://github.com/labd/commercetools-node-mock/pull/373) [`0729881`](https://github.com/labd/commercetools-node-mock/commit/0729881f84338984f2473cd695b40dd2e669289b) Thanks [@stephanbeek](https://github.com/stephanbeek)! - Added support for addDelivery order update action

## 2.65.0

### Minor Changes

- [#370](https://github.com/labd/commercetools-node-mock/pull/370) [`a0f4312`](https://github.com/labd/commercetools-node-mock/commit/a0f43124971ebbaad781c466592338068ad64afd) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Add email token verification

## 2.64.0

### Minor Changes

- [#368](https://github.com/labd/commercetools-node-mock/pull/368) [`a91c04e`](https://github.com/labd/commercetools-node-mock/commit/a91c04e6257c0292177945030be49f1191220403) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Add order search endpoint functionality

## 2.63.0

### Minor Changes

- [#365](https://github.com/labd/commercetools-node-mock/pull/365) [`ef7ef13`](https://github.com/labd/commercetools-node-mock/commit/ef7ef13fbacecf6544a8ce0d0a4e7a54f9f4c654) Thanks [@robertmoelker](https://github.com/robertmoelker)! - Add HighPrecisionMoney support

- [#360](https://github.com/labd/commercetools-node-mock/pull/360) [`06315c6`](https://github.com/labd/commercetools-node-mock/commit/06315c638a8829a58e866e8e570424762ba2fdd9) Thanks [@daanjo3](https://github.com/daanjo3)! - Add basic support for discount codes in the cart repository

## 2.62.1

### Patch Changes

- [#363](https://github.com/labd/commercetools-node-mock/pull/363) [`18bf0cb`](https://github.com/labd/commercetools-node-mock/commit/18bf0cb069717bb828d9fa2fc37d1fcf5449adbd) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - properly fetch the business unit key in getBusinessUnitKeyReference

## 2.62.0

### Minor Changes

- [#361](https://github.com/labd/commercetools-node-mock/pull/361) [`378ad0d`](https://github.com/labd/commercetools-node-mock/commit/378ad0d030b59544d382886b3e461ab7bb5ac3f3) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Add support for as associate shopping lists

## 2.61.3

### Patch Changes

- [#357](https://github.com/labd/commercetools-node-mock/pull/357) [`b07c7c9`](https://github.com/labd/commercetools-node-mock/commit/b07c7c98dd206130fed8d65ce986e21ba984d2d9) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Fix file ref to typings file

- [#359](https://github.com/labd/commercetools-node-mock/pull/359) [`564b3f8`](https://github.com/labd/commercetools-node-mock/commit/564b3f8334e1ab4231b0d5bdecf310eb1f5e1fe6) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - fix: allow business unit address actions to work with key as well as ID

## 2.61.2

### Patch Changes

- [#355](https://github.com/labd/commercetools-node-mock/pull/355) [`263e40f`](https://github.com/labd/commercetools-node-mock/commit/263e40f034c9847432d433d2e312c74f3c175b92) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Fix release by properly referencing the `index.mjs` file in the package.json

## 2.61.1

### Patch Changes

- [#353](https://github.com/labd/commercetools-node-mock/pull/353) [`88af65c`](https://github.com/labd/commercetools-node-mock/commit/88af65c9ac97b5f9b739cb437dc5ec3b7c7b1d75) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Generate an ID for address when one has not been passed

## 2.61.0

### Minor Changes

- [#347](https://github.com/labd/commercetools-node-mock/pull/347) [`c7683d2`](https://github.com/labd/commercetools-node-mock/commit/c7683d2eea6365cd31c91ea8684ca00759ba90e4) Thanks [@tleguijt](https://github.com/tleguijt)! - Add removeQuantity action for inventory entries

### Patch Changes

- [#350](https://github.com/labd/commercetools-node-mock/pull/350) [`cfbc4ac`](https://github.com/labd/commercetools-node-mock/commit/cfbc4aca8416c45c2e78c59969000fae7a5151f4) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Update release process to use trusted publishing

- [#352](https://github.com/labd/commercetools-node-mock/pull/352) [`93cebc5`](https://github.com/labd/commercetools-node-mock/commit/93cebc547a9bdb43fea5f340f647eb7be30ed957) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Update build process for the docker version

- [#350](https://github.com/labd/commercetools-node-mock/pull/350) [`cfbc4ac`](https://github.com/labd/commercetools-node-mock/commit/cfbc4aca8416c45c2e78c59969000fae7a5151f4) Thanks [@mvantellingen](https://github.com/mvantellingen)! - update various depdendencies to resolve potential security issues

## 2.60.0

### Minor Changes

- [#349](https://github.com/labd/commercetools-node-mock/pull/349) [`85b06f7`](https://github.com/labd/commercetools-node-mock/commit/85b06f70426d98359ac6fb182f36cb2c65243df0) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Add taxedPrice to cart and order

- [#346](https://github.com/labd/commercetools-node-mock/pull/346) [`375f7a2`](https://github.com/labd/commercetools-node-mock/commit/375f7a2eb6efc47ec61bcddfb9ed3cea7081c3ef) Thanks [@robertmoelker](https://github.com/robertmoelker)! - feat(cart): add support for set line-item prices

## 2.59.1

### Patch Changes

- [#344](https://github.com/labd/commercetools-node-mock/pull/344) [`0fb00be`](https://github.com/labd/commercetools-node-mock/commit/0fb00bec7af53f6d234f56cbd80f6c686d59fe0e) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Add shippingInfo to orders

## 2.59.0

### Minor Changes

- [#341](https://github.com/labd/commercetools-node-mock/pull/341) [`bde20b2`](https://github.com/labd/commercetools-node-mock/commit/bde20b217f48b4481b8dbb986dce583b9a4e04b9) Thanks [@mikedebock](https://github.com/mikedebock)! - feat: implement support for set line-item custom types and fields on carts and orders

- [#343](https://github.com/labd/commercetools-node-mock/pull/343) [`e36d8dc`](https://github.com/labd/commercetools-node-mock/commit/e36d8dc2e244a334893b77db0c98353358dab84c) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - update MSW depedency to 2.8.4

## 2.58.0

### Minor Changes

- [#340](https://github.com/labd/commercetools-node-mock/pull/340) [`d2e5bf8`](https://github.com/labd/commercetools-node-mock/commit/d2e5bf876f5a1115ef61c34f7ce5579b36cea1f8) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Feat: takes store key from cart draft if not avaiable from context

- [#338](https://github.com/labd/commercetools-node-mock/pull/338) [`a5cc7d7`](https://github.com/labd/commercetools-node-mock/commit/a5cc7d7be0fbc2c04af5e2744f3d00110a3b1350) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Feat: set shipping method from cart draft as shipping method

## 2.57.1

### Patch Changes

- [#336](https://github.com/labd/commercetools-node-mock/pull/336) [`72bae12`](https://github.com/labd/commercetools-node-mock/commit/72bae12a27cbddae74e2c3bae8737da519593b14) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - fix: include business and customer from draft on order import

## 2.57.0

### Minor Changes

- [#332](https://github.com/labd/commercetools-node-mock/pull/332) [`71ecce0`](https://github.com/labd/commercetools-node-mock/commit/71ecce0b638ff3f511259f360ed888d6e3a31798) Thanks [@jsm1t](https://github.com/jsm1t)! - Add support for get my business unit by key

- [#333](https://github.com/labd/commercetools-node-mock/pull/333) [`7948f69`](https://github.com/labd/commercetools-node-mock/commit/7948f69e81b990880bd7c05843204067071ac3f4) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Added additional features to project endpoints, updated project starting defaults to align with commercetools

## 2.56.1

### Patch Changes

- [#331](https://github.com/labd/commercetools-node-mock/pull/331) [`35da11e`](https://github.com/labd/commercetools-node-mock/commit/35da11e6d5ec99c706d2b0e8788357da3346b738) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - fix: make tax rate for custom line item dependent on the cart.shippingAddress.country ?? cart.country

- [#329](https://github.com/labd/commercetools-node-mock/pull/329) [`9a70063`](https://github.com/labd/commercetools-node-mock/commit/9a700636abae01c0e11e8a7acfa9fc54551a9408) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - fix: implement tax rate on custom line items

## 2.56.0

### Minor Changes

- [#326](https://github.com/labd/commercetools-node-mock/pull/326) [`8c3dcfe`](https://github.com/labd/commercetools-node-mock/commit/8c3dcfe0ed475a47f36bed563ee0b4db0ba932c7) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Add support for custom line items on cart

### Patch Changes

- [#320](https://github.com/labd/commercetools-node-mock/pull/320) [`7a466c6`](https://github.com/labd/commercetools-node-mock/commit/7a466c676995602d9f5fb6e9060ed5c40c3e78f2) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - fix: IN operator can be both a list and a single value

- [#327](https://github.com/labd/commercetools-node-mock/pull/327) [`be5a2b5`](https://github.com/labd/commercetools-node-mock/commit/be5a2b55f3264ed2c2a683be78568253f10a7ef5) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Fix IN operator to work correctly with array values in predicate parser

## 2.55.0

### Minor Changes

- [#323](https://github.com/labd/commercetools-node-mock/pull/323) [`e29f6e1`](https://github.com/labd/commercetools-node-mock/commit/e29f6e1573188472c2ae62b70123c6332936caa4) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Add support for attributes at Product level
  Add DiscountGroup, RecurrencePolicy, and RecurringOrder services
  Add PaymentUpdateAction methods
  Add invalidateOlderTokens to customer token creation

## 2.54.0

### Minor Changes

- [#321](https://github.com/labd/commercetools-node-mock/pull/321) [`43a4299`](https://github.com/labd/commercetools-node-mock/commit/43a4299ce2aca587bd2a2a335a802dd2ab1bd121) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Implements the following previously missing BusinessUnit update action handlers:

  - `removeShippingAddressId` - Remove an address ID from shipping addresses
  - `addBillingAddressId` - Add an address ID to billing addresses
  - `removeBillingAddressId` - Remove an address ID from billing addresses
  - `setDefaultBillingAddress` - Set the default billing address
  - `setCustomField` - Set a custom field value on the business unit
  - `setAddressCustomField` - Set a custom field value on a specific address
  - `setAddressCustomType` - Set the custom type for a specific address
  - `removeAssociate` - Remove an associate from the business unit
  - `changeAssociate` - Change an existing associate's role assignments

  Fixes the `changeAddress` action to properly replace an existing address instead of adding a new one.

## 2.53.2

### Patch Changes

- [#318](https://github.com/labd/commercetools-node-mock/pull/318) [`eab2927`](https://github.com/labd/commercetools-node-mock/commit/eab2927a71295b4bd851ee756df6feddac9950cf) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - fix: predicate parser bugs in IN and WITHIN

## 2.53.1

### Patch Changes

- [#316](https://github.com/labd/commercetools-node-mock/pull/316) [`e455a60`](https://github.com/labd/commercetools-node-mock/commit/e455a607cd78573b3e1010cca0e1f0412f9161aa) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Fixes a bug where main variants were not included in where predicates. Fixes a bug where vars were not read in predicates with AND statements

## 2.53.0

### Minor Changes

- [#315](https://github.com/labd/commercetools-node-mock/pull/315) [`f26a6dc`](https://github.com/labd/commercetools-node-mock/commit/f26a6dced59bc100da7b32271e753ab7158a736c) Thanks [@martinaplaceres](https://github.com/martinaplaceres)! - added business unit actions

### Patch Changes

- [#311](https://github.com/labd/commercetools-node-mock/pull/311) [`dbee365`](https://github.com/labd/commercetools-node-mock/commit/dbee365c67a3a6d5f75935a3271b9e529745c0f3) Thanks [@copilot-swe-agent](https://github.com/apps/copilot-swe-agent)! - Add support for filtering on stock in Product Search

## 2.52.0

### Minor Changes

- [#308](https://github.com/labd/commercetools-node-mock/pull/308) [`d711323`](https://github.com/labd/commercetools-node-mock/commit/d71132324fdcebf58d55f31a7ef96b5c2cb9945d) Thanks [@mikedebock](https://github.com/mikedebock)! - add missing "/me/business-units/\*" endpoints

### Patch Changes

- [#306](https://github.com/labd/commercetools-node-mock/pull/306) [`6840ef0`](https://github.com/labd/commercetools-node-mock/commit/6840ef08bec3513661bd1a70699fcf896f326f1b) Thanks [@copilot-swe-agent](https://github.com/apps/copilot-swe-agent)! - Improve test coverage for src/services directory to meet 80% threshold

## 2.51.0

### Minor Changes

- [#298](https://github.com/labd/commercetools-node-mock/pull/298) [`1161924`](https://github.com/labd/commercetools-node-mock/commit/1161924fac0a95bb275729f25518476c0c6c02e2) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Added support for business units to cart creation

- [#295](https://github.com/labd/commercetools-node-mock/pull/295) [`b19fc03`](https://github.com/labd/commercetools-node-mock/commit/b19fc030d362674cb201875afc11deee9fceff86) Thanks [@daanjo3](https://github.com/daanjo3)! - Adds custom line item field handling on cart creation

## 2.50.1

### Patch Changes

- [#296](https://github.com/labd/commercetools-node-mock/pull/296) [`0f56caf`](https://github.com/labd/commercetools-node-mock/commit/0f56caf998100c045e46394b5efed304f0043f64) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Set request document size limit to 16mb to allow for testing scenarios with large documents

## 2.50.0

### Minor Changes

- [`393f1b3`](https://github.com/labd/commercetools-node-mock/commit/393f1b396dde1c7258ff2abe50c0a7dd57b29b0c) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Only release ESM version

- [`393f1b3`](https://github.com/labd/commercetools-node-mock/commit/393f1b396dde1c7258ff2abe50c0a7dd57b29b0c) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Cleanup dependencies and use built-in where possible

- [`393f1b3`](https://github.com/labd/commercetools-node-mock/commit/393f1b396dde1c7258ff2abe50c0a7dd57b29b0c) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Switch from `tsup` to `tsdown` for packaging

### Patch Changes

- [`0568d33`](https://github.com/labd/commercetools-node-mock/commit/0568d330b9a40a8df315ebf09010ad08415e089f) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Replace isEqual with isDeepStrictEqual

## 2.50.0-beta.0

### Minor Changes

- [`393f1b3`](https://github.com/labd/commercetools-node-mock/commit/393f1b396dde1c7258ff2abe50c0a7dd57b29b0c) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Only release ESM version

- [`393f1b3`](https://github.com/labd/commercetools-node-mock/commit/393f1b396dde1c7258ff2abe50c0a7dd57b29b0c) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Cleanup dependencies and use built-in where possible

- [`393f1b3`](https://github.com/labd/commercetools-node-mock/commit/393f1b396dde1c7258ff2abe50c0a7dd57b29b0c) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Switch from `tsup` to `tsdown` for packaging

### Patch Changes

- [`0568d33`](https://github.com/labd/commercetools-node-mock/commit/0568d330b9a40a8df315ebf09010ad08415e089f) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Replace isEqual with isDeepStrictEqual

## 2.49.1

### Patch Changes

- [#291](https://github.com/labd/commercetools-node-mock/pull/291) [`0d2119b`](https://github.com/labd/commercetools-node-mock/commit/0d2119b2df0f5811e724ebddb0af77de760d40b8) Thanks [@davidweterings](https://github.com/davidweterings)! - Fix removeShippingMethod not working

## 2.49.0

### Minor Changes

- [#289](https://github.com/labd/commercetools-node-mock/pull/289) [`c1ef7a3`](https://github.com/labd/commercetools-node-mock/commit/c1ef7a3bc65430d3fe04096dd406fb7a36c2e668) Thanks [@davidweterings](https://github.com/davidweterings)! - Add setShippingAddressCustomField and removeShippingMethod

## 2.48.1

### Patch Changes

- [`2564e8c`](https://github.com/labd/commercetools-node-mock/commit/2564e8c32954c66303a509127c6f1201aa7916af) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Fix readable stream error

## 2.48.0

### Minor Changes

- [`b1c9fbf`](https://github.com/labd/commercetools-node-mock/commit/b1c9fbfb45b02b84d111e728003efc1370a6d009) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add retrieval of quote requests using as-associate endpoint

### Patch Changes

- [`94d2786`](https://github.com/labd/commercetools-node-mock/commit/94d278696c96cb3f9c9fb7d8d5706e6a743e4d37) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Improve 404 response on get by id and get by key calls

## 2.47.1

### Patch Changes

- [`7729301`](https://github.com/labd/commercetools-node-mock/commit/7729301c13372a10c331e228dddda7a75453ef49) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Upgrade dependencies (express 5 and more)

## 2.47.0

### Minor Changes

- [#281](https://github.com/labd/commercetools-node-mock/pull/281) [`c38c5f3`](https://github.com/labd/commercetools-node-mock/commit/c38c5f3e5b7e55d19757fbad897a067b576ec93c) Thanks [@jsm1t](https://github.com/jsm1t)! - Product search - add support for values in exact query

- [#285](https://github.com/labd/commercetools-node-mock/pull/285) [`ae6d8c5`](https://github.com/labd/commercetools-node-mock/commit/ae6d8c5f695e4c3bea2bc04651800582cdee0f33) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Update the `@commercetools/platform-sdk` version

- [#285](https://github.com/labd/commercetools-node-mock/pull/285) [`3ff268c`](https://github.com/labd/commercetools-node-mock/commit/3ff268c17798be5789a74c7b3897d4e5fc34260a) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add really basic quote functionality suppport, this is far from working correctly, but a good start

## 2.46.0

### Minor Changes

- [#277](https://github.com/labd/commercetools-node-mock/pull/277) [`3e41eaf`](https://github.com/labd/commercetools-node-mock/commit/3e41eaf135f84d7b3d2c76bbc5aa5fd5119a6c6d) Thanks [@jsm1t](https://github.com/jsm1t)! - Add support for availability querying in product search

### Patch Changes

- [#272](https://github.com/labd/commercetools-node-mock/pull/272) [`6a3b6ed`](https://github.com/labd/commercetools-node-mock/commit/6a3b6edb765bce0cf8139455eaa032629c78e57b) Thanks [@jsm1t](https://github.com/jsm1t)! - Fix predicate parser identifying uuid property key as int

- [#279](https://github.com/labd/commercetools-node-mock/pull/279) [`3e606b8`](https://github.com/labd/commercetools-node-mock/commit/3e606b8de3c10381558a99e4416c49e6ecd879e1) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Support setting `customerID` when creating a cart

## 2.45.1

### Patch Changes

- [`7ee6729`](https://github.com/labd/commercetools-node-mock/commit/7ee6729eb9700f6810e8f249d962b83ca27b58bb) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Support product images and assets creation

## 2.45.0

### Minor Changes

- [#275](https://github.com/labd/commercetools-node-mock/pull/275) [`66846fb`](https://github.com/labd/commercetools-node-mock/commit/66846fb9663ad7cd00139f7c848b30964501e971) Thanks [@jsm1t](https://github.com/jsm1t)! - Add support for adding a key when creating a payment

## 2.44.0

### Minor Changes

- [#273](https://github.com/labd/commercetools-node-mock/pull/273) [`44de8b7`](https://github.com/labd/commercetools-node-mock/commit/44de8b788d278facdd4a36d0a6afc2f8f497f042) Thanks [@Swendude](https://github.com/Swendude)! - Add support for key field in addLineItem actions

## 2.43.3

### Patch Changes

- [#270](https://github.com/labd/commercetools-node-mock/pull/270) [`9eccae3`](https://github.com/labd/commercetools-node-mock/commit/9eccae3644c6bde0c312c1625accd597a19f0efb) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Remove unused argument from `getHandlers()`

## 2.43.2

### Patch Changes

- [#268](https://github.com/labd/commercetools-node-mock/pull/268) [`0212cb4`](https://github.com/labd/commercetools-node-mock/commit/0212cb484b1f974fa5db42660622eeb5455d9178) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add `ctMock().getHandlers()` to return all msw handlers for initial setup

## 2.43.1

### Patch Changes

- [#266](https://github.com/labd/commercetools-node-mock/pull/266) [`8d8e802`](https://github.com/labd/commercetools-node-mock/commit/8d8e802f8f8e829becb1b7f1d25020e6e2a2342f) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Remove errornous console.error statemetn for concurrent modifications

## 2.43.0

### Minor Changes

- [#263](https://github.com/labd/commercetools-node-mock/pull/263) [`55b0bfc`](https://github.com/labd/commercetools-node-mock/commit/55b0bfc56198247c9d96bcb2ed4ea14c40294d0a) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add a `strict` boolean option to make the mock service strict and throw errors when certain values are missing

- [#246](https://github.com/labd/commercetools-node-mock/pull/246) [`2774582`](https://github.com/labd/commercetools-node-mock/commit/27745827102d9278cf2c5ca04df1529d293a6b3d) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add deprecation warning for `ctMock.add()`

## 2.42.1

### Patch Changes

- [#261](https://github.com/labd/commercetools-node-mock/pull/261) [`d20c176`](https://github.com/labd/commercetools-node-mock/commit/d20c17699e97f6b04a57c4b26cd994b74374d29b) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Added missing mutations for custom fields on associate roles, product selections and business units

## 2.42.0

### Minor Changes

- [#259](https://github.com/labd/commercetools-node-mock/pull/259) [`a7166d7`](https://github.com/labd/commercetools-node-mock/commit/a7166d79fe315a9244daa17df648674ba9ce234f) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Support as-associate endpoints for carts and orders

### Patch Changes

- [#257](https://github.com/labd/commercetools-node-mock/pull/257) [`36c79e2`](https://github.com/labd/commercetools-node-mock/commit/36c79e20acac4d8ab13397fc3ae3f653fe7da061) Thanks [@jsm1t](https://github.com/jsm1t)! - Allow setting associates to business unit, if its created without associates

## 2.41.1

### Patch Changes

- [#254](https://github.com/labd/commercetools-node-mock/pull/254) [`424a375`](https://github.com/labd/commercetools-node-mock/commit/424a375a50775b304ccedeb85569202257d151f2) Thanks [@jsm1t](https://github.com/jsm1t)! - Fix setting stores to customer by storekey

## 2.41.0

### Minor Changes

- [#248](https://github.com/labd/commercetools-node-mock/pull/248) [`1530420`](https://github.com/labd/commercetools-node-mock/commit/1530420ce67810bc7f88e90b3c4de46b98c9bbca) Thanks [@gijsmin](https://github.com/gijsmin)! - add missing addParcelCustomField action to order

- [#252](https://github.com/labd/commercetools-node-mock/pull/252) [`f40bbea`](https://github.com/labd/commercetools-node-mock/commit/f40bbea082333c3f3efbf175f033e6b807e61ebf) Thanks [@mikedebock](https://github.com/mikedebock)! - Add support for lowercaseEmail on customers

### Patch Changes

- [#251](https://github.com/labd/commercetools-node-mock/pull/251) [`f61e38d`](https://github.com/labd/commercetools-node-mock/commit/f61e38dc32af4094c49618354c4ea393d35baaab) Thanks [@jsm1t](https://github.com/jsm1t)! - Fix customer not being allowed to have no stores

## 2.40.0

### Minor Changes

- [#249](https://github.com/labd/commercetools-node-mock/pull/249) [`280f73a`](https://github.com/labd/commercetools-node-mock/commit/280f73aa045b7e9ed5058f95110ae6cbb47e04a3) Thanks [@jsm1t](https://github.com/jsm1t)! - Add support for setting stores on customers

## 2.39.0

### Minor Changes

- [#242](https://github.com/labd/commercetools-node-mock/pull/242) [`c970b6e`](https://github.com/labd/commercetools-node-mock/commit/c970b6e008b5571cae07d5646bb9251f13fd75c3) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Added cart discount set stores support

## 2.38.0

### Minor Changes

- [#245](https://github.com/labd/commercetools-node-mock/pull/245) [`ac90ac3`](https://github.com/labd/commercetools-node-mock/commit/ac90ac32d3a33c22b94a4f97fd100f379f4714f6) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Improve mocking of customer updates. This includes adding support for
  `removeAddress`, `removeBillingAddressId`, `removeShippingAddressId`,
  `setCustomerGroup`, `setDateOfBirth`, `setDefaultShippingAddress`,
  `setDefaultBillingAddress`, `setMiddleName`, `setTitle`.

- [`d9cc9b1`](https://github.com/labd/commercetools-node-mock/commit/d9cc9b1e4f712a5f77c3366ff36b15f09dd8cf99) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Use type-safe quality operators (`===`)

### Patch Changes

- [#243](https://github.com/labd/commercetools-node-mock/pull/243) [`3a148e0`](https://github.com/labd/commercetools-node-mock/commit/3a148e03fd1854e2eae3b5539f7fe25d57040613) Thanks [@jsm1t](https://github.com/jsm1t)! - Fix for defaultBillingAddress & defaultShippingAddress customer create options not working

## 2.37.0

### Minor Changes

- [#236](https://github.com/labd/commercetools-node-mock/pull/236) [`d11863d`](https://github.com/labd/commercetools-node-mock/commit/d11863d759036f82c1028184f01ac8b11cc182ac) Thanks [@saraghaedi](https://github.com/saraghaedi)! - add handler for creating in-store customer token

- [#241](https://github.com/labd/commercetools-node-mock/pull/241) [`1c9f082`](https://github.com/labd/commercetools-node-mock/commit/1c9f082c6219ac2c30039fd9049bcf2bcd503213) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Added support for more search indexes on projects

## 2.36.0

### Minor Changes

- [#237](https://github.com/labd/commercetools-node-mock/pull/237) [`a0525a4`](https://github.com/labd/commercetools-node-mock/commit/a0525a4a25daa9f32d985e6e6e1968f19860a826) Thanks [@saraghaedi](https://github.com/saraghaedi)! - implement my business unit service

- [#238](https://github.com/labd/commercetools-node-mock/pull/238) [`b86edf4`](https://github.com/labd/commercetools-node-mock/commit/b86edf48ddc9fc3e43d04f0863c5aba4fc8f929c) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add ability to set shipping and billing addresses when creating customer

## 2.35.0

### Minor Changes

- [#234](https://github.com/labd/commercetools-node-mock/pull/234) [`83dd885`](https://github.com/labd/commercetools-node-mock/commit/83dd885ad5ff6f121c7a9d1ac3f55ef084b7170c) Thanks [@mickdekkers](https://github.com/mickdekkers)! - Populate cart.shippingInfo when setShippingMethod is called

## 2.34.3

### Patch Changes

- [#232](https://github.com/labd/commercetools-node-mock/pull/232) [`860a1b5`](https://github.com/labd/commercetools-node-mock/commit/860a1b538aa674b8b39b089cb540cd2b9e11e886) Thanks [@davidweterings](https://github.com/davidweterings)! - Set store key reference on create cart

## 2.34.2

### Patch Changes

- [#230](https://github.com/labd/commercetools-node-mock/pull/230) [`a8ae588`](https://github.com/labd/commercetools-node-mock/commit/a8ae5889389f3102bbe1ae81fc3eda8db1f27cf5) Thanks [@webwiebe](https://github.com/webwiebe)! - copy properties from cart to order on create from cart

## 2.34.1

### Patch Changes

- [#228](https://github.com/labd/commercetools-node-mock/pull/228) [`de9d25d`](https://github.com/labd/commercetools-node-mock/commit/de9d25de1744100245dfee881bddfd32679112ea) Thanks [@alexfaxe](https://github.com/alexfaxe)! - Reverts breaking change

## 2.34.0

### Minor Changes

- [#226](https://github.com/labd/commercetools-node-mock/pull/226) [`a86d8c3`](https://github.com/labd/commercetools-node-mock/commit/a86d8c340380b2b15cd648215e9d4fb22ffa5e05) Thanks [@alexfaxe](https://github.com/alexfaxe)! - Removes the light-my-request dependency

## 2.33.1

### Patch Changes

- [#224](https://github.com/labd/commercetools-node-mock/pull/224) [`1177aa1`](https://github.com/labd/commercetools-node-mock/commit/1177aa1b26cb52e443868da18d79cb5f254ed462) Thanks [@webwiebe](https://github.com/webwiebe)! - Added the setShippingAddressCustomType and setBillingAddressCustomType actions to the cart repository

## 2.33.0

### Minor Changes

- [#221](https://github.com/labd/commercetools-node-mock/pull/221) [`70fee89`](https://github.com/labd/commercetools-node-mock/commit/70fee89ccae1eff09a4534bf118a2c3e120daf5e) Thanks [@mikedebock](https://github.com/mikedebock)! - add support for "setPurchaseOrderNumber" order update action

## 2.32.0

### Minor Changes

- [#219](https://github.com/labd/commercetools-node-mock/pull/219) [`0fd9b7b`](https://github.com/labd/commercetools-node-mock/commit/0fd9b7b4b43ac79f083dc9cdc220efc185aaa56a) Thanks [@mikedebock](https://github.com/mikedebock)! - add support for "addAddress", "addBillingAddressId" and "addShippingAddressId" customer update actions

## 2.31.2

### Patch Changes

- [#217](https://github.com/labd/commercetools-node-mock/pull/217) [`d5709d1`](https://github.com/labd/commercetools-node-mock/commit/d5709d1fb5c45684b3f2ce2009c3fbebd2f9b2e2) Thanks [@callumhemming](https://github.com/callumhemming)! - allows addedAt override in add to cart and add to wishlist

## 2.31.1

### Patch Changes

- [#215](https://github.com/labd/commercetools-node-mock/pull/215) [`4162caa`](https://github.com/labd/commercetools-node-mock/commit/4162caa9560b24981f1de8d58df5f3384a3d5464) Thanks [@alexfaxe](https://github.com/alexfaxe)! - Adds support for custom fields in 'addLineItem'

## 2.31.0

### Minor Changes

- [#213](https://github.com/labd/commercetools-node-mock/pull/213) [`aefebc7`](https://github.com/labd/commercetools-node-mock/commit/aefebc73ae155de4a646bd6cc0e5ab17b3be5a73) Thanks [@jsm1t](https://github.com/jsm1t)! - Add filtering with search query to product search

## 2.30.1

### Patch Changes

- [#211](https://github.com/labd/commercetools-node-mock/pull/211) [`91b0255`](https://github.com/labd/commercetools-node-mock/commit/91b0255239141c6f251c648414204d834481b0d5) Thanks [@yugaWicaksono](https://github.com/yugaWicaksono)! - Added missing test OrderChangeShipmentStateAction in order action

## 2.30.0

### Minor Changes

- [#209](https://github.com/labd/commercetools-node-mock/pull/209) [`2b74155`](https://github.com/labd/commercetools-node-mock/commit/2b741559ba28f16725ed2f8d940378d305b2f06f) Thanks [@borisvankatwijk](https://github.com/borisvankatwijk)! - Addition of "products/search" POST endpoint. Also known as "Storefront Search -> Product Search".

## 2.29.1

### Patch Changes

- [#207](https://github.com/labd/commercetools-node-mock/pull/207) [`28bca80`](https://github.com/labd/commercetools-node-mock/commit/28bca80473015efaae94e918f4c998f6ddd06629) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Added additional options to project settings

## 2.29.0

### Minor Changes

- [#199](https://github.com/labd/commercetools-node-mock/pull/199) [`be62944`](https://github.com/labd/commercetools-node-mock/commit/be62944a5e47e03ce9ed59ea24cfee790d95320e) Thanks [@leongraumans](https://github.com/leongraumans)! - add support for "setProductPriceCustomField" product update action

## 2.28.1

### Patch Changes

- [#204](https://github.com/labd/commercetools-node-mock/pull/204) [`a4e5a6c`](https://github.com/labd/commercetools-node-mock/commit/a4e5a6c4502e353b607e1fd3c854ef78c52951fc) Thanks [@yugaWicaksono](https://github.com/yugaWicaksono)! - Added missing test to cover OrderSetDeliveryCustomFieldAction in the form of method setDeliveryCustomField inside of OrderUpdateHandler

## 2.28.0

### Minor Changes

- [#202](https://github.com/labd/commercetools-node-mock/pull/202) [`8737a6a`](https://github.com/labd/commercetools-node-mock/commit/8737a6aff198eb26f82ddbc2de32e664bb82e742) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Fixed issues with business units, updated sdk to latest

## 2.27.0

### Minor Changes

- [`2b5dc4c`](https://github.com/labd/commercetools-node-mock/commit/2b5dc4c2acf59b8f38c16073321865a2bcad381f) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Implement customer reset flow for global scope

## 2.26.1

### Patch Changes

- [#194](https://github.com/labd/commercetools-node-mock/pull/194) [`cb84e0a`](https://github.com/labd/commercetools-node-mock/commit/cb84e0a16c3602c770ba906619b13e86d49fa5bd) Thanks [@pvaneveld](https://github.com/pvaneveld)! - Add support for customer set custom type

## 2.26.0

### Minor Changes

- [#191](https://github.com/labd/commercetools-node-mock/pull/191) [`ffcbd97`](https://github.com/labd/commercetools-node-mock/commit/ffcbd97af8921af1c97f616fdb4b474744f73ae8) Thanks [@pvaneveld](https://github.com/pvaneveld)! - add support for customer setLocale action

## 2.25.0

### Minor Changes

- [#190](https://github.com/labd/commercetools-node-mock/pull/190) [`7cce673`](https://github.com/labd/commercetools-node-mock/commit/7cce673e23b76acccd51e2682ffc36c13efa245b) Thanks [@pvaneveld](https://github.com/pvaneveld)! - add support for "setExternalId" customer update action

## 2.24.0

### Minor Changes

- [#188](https://github.com/labd/commercetools-node-mock/pull/188) [`a21f259`](https://github.com/labd/commercetools-node-mock/commit/a21f25920e77842b390384458847f2e909eac35a) Thanks [@pvaneveld](https://github.com/pvaneveld)! - add support for the customer email verify flow

### Patch Changes

- [#186](https://github.com/labd/commercetools-node-mock/pull/186) [`5cdc614`](https://github.com/labd/commercetools-node-mock/commit/5cdc614346d5a69000e0d0cb895531d3a0398a20) Thanks [@mikedebock](https://github.com/mikedebock)! - Fix customObject withContainer postProcessResource arguments

## 2.23.0

### Minor Changes

- [#181](https://github.com/labd/commercetools-node-mock/pull/181) [`934673b`](https://github.com/labd/commercetools-node-mock/commit/934673b89c99f7d447d4f89ecf6a2491464c2644) Thanks [@TiagoUmemura](https://github.com/TiagoUmemura)! - update express version to 4.19.2

### Patch Changes

- [#182](https://github.com/labd/commercetools-node-mock/pull/182) [`f306d61`](https://github.com/labd/commercetools-node-mock/commit/f306d618f9b4b4b6cd4c28bbfa0ccf80a02a618e) Thanks [@jsm1t](https://github.com/jsm1t)! - fixes matching of queries for array objects in predicate parser

- [#183](https://github.com/labd/commercetools-node-mock/pull/183) [`0d0f617`](https://github.com/labd/commercetools-node-mock/commit/0d0f6178210330ddde18907180a9737dd666b78c) Thanks [@jsm1t](https://github.com/jsm1t)! - Fix eslint & prettier errors

## 2.22.1

### Patch Changes

- [#178](https://github.com/labd/commercetools-node-mock/pull/178) [`871e39a`](https://github.com/labd/commercetools-node-mock/commit/871e39afedbabd26d93965436ad87723ca6a1c16) Thanks [@leongraumans](https://github.com/leongraumans)! - Add changeTaxRoundingMode to cart mock

## 2.22.0

### Minor Changes

- [#176](https://github.com/labd/commercetools-node-mock/pull/176) [`0999495`](https://github.com/labd/commercetools-node-mock/commit/09994959ee23d259095eb733fbfdf14e6da7103e) Thanks [@tleguijt](https://github.com/tleguijt)! - Add support for cart setCustomerId and setAnonymousId action

- [#176](https://github.com/labd/commercetools-node-mock/pull/176) [`0999495`](https://github.com/labd/commercetools-node-mock/commit/09994959ee23d259095eb733fbfdf14e6da7103e) Thanks [@tleguijt](https://github.com/tleguijt)! - Include `custom` when creating order from cart

## 2.21.2

### Patch Changes

- [`222fa1c`](https://github.com/labd/commercetools-node-mock/commit/222fa1c983b0e8b04e81ba63133eb5157c523a16) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Handle `var.*` in query endpoints correctly

## 2.21.1

### Patch Changes

- [`3ed13bb`](https://github.com/labd/commercetools-node-mock/commit/3ed13bbb170852c6b2594fd93cd9900c3445237f) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add missing fields to category creation

## 2.21.0

### Minor Changes

- [`7454fda`](https://github.com/labd/commercetools-node-mock/commit/7454fda28162609081cc05a44c9b06c61a5b0776) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Improve the customer create endpoint

### Patch Changes

- [`5f7dee5`](https://github.com/labd/commercetools-node-mock/commit/5f7dee552e858d565d0812788b5073516b63aabb) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Handle category expand when doing queries

## 2.20.2

### Patch Changes

- [`756c94b`](https://github.com/labd/commercetools-node-mock/commit/756c94b413792dc4512c124562129d95ce10a8d1) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Properly handle expanding ancestors on Category

## 2.20.1

### Patch Changes

- [`08e651b`](https://github.com/labd/commercetools-node-mock/commit/08e651b5d60554b5bd40862b134ece0b11833a91) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Return proper values for Category.ancestors

## 2.20.0

### Minor Changes

- [#169](https://github.com/labd/commercetools-node-mock/pull/169) [`09da22d`](https://github.com/labd/commercetools-node-mock/commit/09da22dd853eda9018b8a2109a1019f4e823cffb) Thanks [@mikedebock](https://github.com/mikedebock)! - add support for customer setCustomerId action

## 2.19.0

### Minor Changes

- [#166](https://github.com/labd/commercetools-node-mock/pull/166) [`851ab0b`](https://github.com/labd/commercetools-node-mock/commit/851ab0bcf61d09e1a375d9d0958b9c2a03035f6c) Thanks [@mikedebock](https://github.com/mikedebock)! - add support for customer setSalutation action

- [#164](https://github.com/labd/commercetools-node-mock/pull/164) [`879a26c`](https://github.com/labd/commercetools-node-mock/commit/879a26c266852ed06a6306f37518c0c16f772d55) Thanks [@stephanbeek](https://github.com/stephanbeek)! - add support for customer setKey action

## 2.18.2

### Patch Changes

- [`8474dda`](https://github.com/labd/commercetools-node-mock/commit/8474ddaea428c93fe96973a102d2f6709e3c14cc) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Use `SetupServerApi` for registerHandler as type

## 2.18.1

### Patch Changes

- [`e9f337a`](https://github.com/labd/commercetools-node-mock/commit/e9f337a4f62c94431993dc8fd52a469742e1625f) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Validate update json body for version and actions

## 2.18.0

### Minor Changes

- [`2c6e829`](https://github.com/labd/commercetools-node-mock/commit/2c6e82912a62ba1ddc6de678e96955c86d02e90c) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Refactor customer password reset flow to better mock commercetools

- [`d801cf3`](https://github.com/labd/commercetools-node-mock/commit/d801cf3b7ccfacb50bea51503445911c00043371) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Show deprecation warnings when start() and stop() are used.

## 2.17.1

### Patch Changes

- [`f101f3b`](https://github.com/labd/commercetools-node-mock/commit/f101f3b974c2b36aad6065fe652c4a6ce1931825) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Return correct type for customer create (CustomerSignInResult)

- [`19df959`](https://github.com/labd/commercetools-node-mock/commit/19df959556216ea7e56e82b8e3ebd39f1b2a84e8) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Format the refresh tokens to match commercetools

## 2.17.0

### Minor Changes

- [#158](https://github.com/labd/commercetools-node-mock/pull/158) [`91c4637`](https://github.com/labd/commercetools-node-mock/commit/91c46376c026246c33bf26bb1c2fa3ef5989aa3a) Thanks [@mikedebock](https://github.com/mikedebock)! - add support for cart setDirectDiscounts action

## 2.16.1

### Patch Changes

- [#156](https://github.com/labd/commercetools-node-mock/pull/156) [`c426209`](https://github.com/labd/commercetools-node-mock/commit/c42620971baba43940c8bd97fd9be677ac48ce80) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - correctly set productID on ShoppingListLineItem when adding line item by sku

## 2.16.0

### Minor Changes

- [#154](https://github.com/labd/commercetools-node-mock/pull/154) [`282bf59`](https://github.com/labd/commercetools-node-mock/commit/282bf5967a0cac36e97f6a17a11c1e3314962320) Thanks [@mikedebock](https://github.com/mikedebock)! - add support for customer setCustomerNumber action

- [#152](https://github.com/labd/commercetools-node-mock/pull/152) [`7c83048`](https://github.com/labd/commercetools-node-mock/commit/7c8304875c57acd214eb0190808325f14714327a) Thanks [@BramKaashoek](https://github.com/BramKaashoek)! - Adds variant IDs when creating ShoppingListLineItems. Implement Variant expansion on ShoppingListLineItems. Implement ShoppingList update actions.

## 2.15.0

### Minor Changes

- [`c36ccb6`](https://github.com/labd/commercetools-node-mock/commit/c36ccb6da4ad4674cb4d54f73d9cbd7949dc7c2b) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Implement all Payment update actions

## 2.14.2

### Patch Changes

- [#148](https://github.com/labd/commercetools-node-mock/pull/148) [`438fc00`](https://github.com/labd/commercetools-node-mock/commit/438fc009173169d44515b55ac64a5a3bab3eae08) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Fixed /me password not found error response

## 2.14.1

### Patch Changes

- [#145](https://github.com/labd/commercetools-node-mock/pull/145) [`7c2c3ca`](https://github.com/labd/commercetools-node-mock/commit/7c2c3ca2348675a39067d4d5a5f9f47f01efdfe9) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Added additional functionality to customer and me/customer

## 2.14.0

### Minor Changes

- [`73efc3d`](https://github.com/labd/commercetools-node-mock/commit/73efc3de72227a6cf65e27ed75cb086c13647ff1) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add various update actions to the Payment API

- [`82a4dc6`](https://github.com/labd/commercetools-node-mock/commit/82a4dc66aa03493d126b1e1a6c3bc15fcedd50c9) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Update all dependencies to their latest version

## 2.13.0

### Minor Changes

- [#143](https://github.com/labd/commercetools-node-mock/pull/143) [`b3dd521`](https://github.com/labd/commercetools-node-mock/commit/b3dd521363fb4ceefdfe721ff4e9e3ddcbb4ed03) Thanks [@mikedebock](https://github.com/mikedebock)! - Add order syncInfo support

## 2.12.2

### Patch Changes

- [`04c9b41`](https://github.com/labd/commercetools-node-mock/commit/04c9b4121f412103f02839bb2189c5dda26a466b) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Read refresh token from body

## 2.12.1

### Patch Changes

- [`ffa83f9`](https://github.com/labd/commercetools-node-mock/commit/ffa83f978c8d2762738f1ab724fda9a318d4eb62) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Expose the authServer publically

## 2.12.0

### Minor Changes

- [`6f0dc45`](https://github.com/labd/commercetools-node-mock/commit/6f0dc4563898dfae87cc60c023437b72e0b1f516) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add support for refresh token flow

## 2.11.0

### Minor Changes

- [`a9f0031`](https://github.com/labd/commercetools-node-mock/commit/a9f00315e3de828f4d4fecc04fd0854510e62ff4) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add ability to create anonymous tokens

## 2.10.0

### Minor Changes

- [#136](https://github.com/labd/commercetools-node-mock/pull/136) [`7927c24`](https://github.com/labd/commercetools-node-mock/commit/7927c24c35e1213755dca65235b70078113e9075) Thanks [@mikedebock](https://github.com/mikedebock)! - add support for cart recalculate action

## 2.9.0

### Minor Changes

- [`bab0609`](https://github.com/labd/commercetools-node-mock/commit/bab060977c0e00f513db63dda1218677754d8f1c) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add cart action to set custom shipping method

- [`31bce78`](https://github.com/labd/commercetools-node-mock/commit/31bce78fd80e1bd8dc39c5181d86b69d6ecd9d67) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Improve support for custom-objects

- [`768cb56`](https://github.com/labd/commercetools-node-mock/commit/768cb569594d87647d7881ae5f9dd7cd53b9b380) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Improve mocking of the shipping-methods/matching-cart endpoint

### Patch Changes

- [`abc58e8`](https://github.com/labd/commercetools-node-mock/commit/abc58e836bfbb37137a8369f5b0927c2da0cb31d) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Disable token validation if the validate flag is not set

## 2.8.0

### Minor Changes

- [`361fbef`](https://github.com/labd/commercetools-node-mock/commit/361fbef5983b7f150487cef830f4aed72d059586) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add support for reviews endpoint

- [`16e1237`](https://github.com/labd/commercetools-node-mock/commit/16e12373da7b45c6332ea1549842b8721cef05a2) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add support for returnInfo on orders

- [`61e5729`](https://github.com/labd/commercetools-node-mock/commit/61e5729f2777d066e78328b276507d7e19d2bcad) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add priceSelector logic to product-projections query endpoint

### Patch Changes

- [`dded2b9`](https://github.com/labd/commercetools-node-mock/commit/dded2b9ce4dda72a3057b61151f7852adaab7cd2) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Expose the MSW server via mswServer()

- [`efc6495`](https://github.com/labd/commercetools-node-mock/commit/efc64953ee32c0d1cc3f2b2b97d6b00259b09227) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Upgrade to commercetools sdk 6.0.0

- [`a7d3305`](https://github.com/labd/commercetools-node-mock/commit/a7d3305e3e8428095cf93dcdf9eb78a1599a0059) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Don't overwrite the expanded obj if already set

- [`aa4c63a`](https://github.com/labd/commercetools-node-mock/commit/aa4c63af0770665a2054ac23e591bc76e1af4475) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Keep price channel intact when creating product

## 2.7.0

### Minor Changes

- [`b1370cf`](https://github.com/labd/commercetools-node-mock/commit/b1370cfbb2b43f136a37473fcc1fb41d75e08fe8) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Improve support for /me endpoint

### Patch Changes

- [`f6f9069`](https://github.com/labd/commercetools-node-mock/commit/f6f90692099a83f8fa755c29fd3b8d0e7dc5f7b8) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Don't clear msw handlers when calling ctMock.clear()

## 2.6.0

### Minor Changes

- [`419a0e1`](https://github.com/labd/commercetools-node-mock/commit/419a0e1556aeb220dd142f8ecc0cbbf01c7bec2a) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Improve integration options with msw by adding registerHandlers()

## 2.5.0

### Minor Changes

- [#130](https://github.com/labd/commercetools-node-mock/pull/130) [`1197e45`](https://github.com/labd/commercetools-node-mock/commit/1197e457be3255b87c5228c0ba258a98368e112e) Thanks [@mikedebock](https://github.com/mikedebock)! - Add support for HEAD requests

## 2.4.0

### Minor Changes

- [#129](https://github.com/labd/commercetools-node-mock/pull/129) [`92a232f`](https://github.com/labd/commercetools-node-mock/commit/92a232f12cc6ba0ff3cfcc76a1dcecc5f576a172) Thanks [@whyhankee](https://github.com/whyhankee)! - feat(categories): add extra actions

  - changeName
  - changeParent

- [#126](https://github.com/labd/commercetools-node-mock/pull/126) [`a0946b7`](https://github.com/labd/commercetools-node-mock/commit/a0946b710911d3303727ce331a970a30643114fc) Thanks [@TiagoUmemura](https://github.com/TiagoUmemura)! - add support for setAttributeInAllVariants

## 2.3.0

### Minor Changes

- [`4c09caf`](https://github.com/labd/commercetools-node-mock/commit/4c09caf4b76c4c78120171065c4ac1944108593d) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Extended product resource support

## 2.2.0

### Minor Changes

- [`f66d431`](https://github.com/labd/commercetools-node-mock/commit/f66d431882a3044e1d51dcbcff9259573ec3fed6) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Fix Premature close errors by switching from supertest to light-my-request for mapping between msw and express

## 2.1.0

### Minor Changes

- [#120](https://github.com/labd/commercetools-node-mock/pull/120) [`5bf3c6e`](https://github.com/labd/commercetools-node-mock/commit/5bf3c6e88a9903aa45a6341bacb70bf61a20d4b6) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Improve mocking of customer authentication

## 2.0.0

### Major Changes

- [#108](https://github.com/labd/commercetools-node-mock/pull/108) [`0073abe`](https://github.com/labd/commercetools-node-mock/commit/0073abe1ff75a4bd8b9150cd053b77f0649576ca) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Switch from nock to MSW 2.0 to support native fetch calls. This requires Node 18+

## 1.11.0

### Minor Changes

- [#117](https://github.com/labd/commercetools-node-mock/pull/117) [`a8b52d9`](https://github.com/labd/commercetools-node-mock/commit/a8b52d988ae1b0981dbd75efea5941901e6d204d) Thanks [@mikedebock](https://github.com/mikedebock)! - add support for cart addItemShippingAddress and setLineItemShippingDetails

## 1.10.0

### Minor Changes

- [#115](https://github.com/labd/commercetools-node-mock/pull/115) [`73ef7a2`](https://github.com/labd/commercetools-node-mock/commit/73ef7a2db088b6a0cd7f1e84d8db8d314d9becd0) Thanks [@tleguijt](https://github.com/tleguijt)! - add support for cart removeDiscountCode action

## 1.9.0

### Minor Changes

- [`44822ab`](https://github.com/labd/commercetools-node-mock/commit/44822abb6aeb80cf1a0e8af73b6849e08205e514) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Added support for business units

- [`44822ab`](https://github.com/labd/commercetools-node-mock/commit/44822abb6aeb80cf1a0e8af73b6849e08205e514) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Added SetCustomType action for CartDiscount

## 1.8.1

### Patch Changes

- [#104](https://github.com/labd/commercetools-node-mock/pull/104) [`4d83b97`](https://github.com/labd/commercetools-node-mock/commit/4d83b97b2fe9e550c87482c0c7c2a052a62b47f7) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Improve mocking of the product projection search

## 1.8.0

### Minor Changes

- [`fef6934`](https://github.com/labd/commercetools-node-mock/commit/fef6934083e1155b060354fe43dd742c2f192b1b) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Added changeBuyerAssignable action to associate-role repo

## 1.7.0

### Minor Changes

- [`df59ca9`](https://github.com/labd/commercetools-node-mock/commit/df59ca96acda8d9a6d02a3e98b7dc4a29a89edb2) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Added associate role resources

## 1.6.2

### Patch Changes

- [`1396677`](https://github.com/labd/commercetools-node-mock/commit/1396677abbf57f20270b7708a2139e3f4a5a9985) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Added category asset actions and cart discount custom fields

## 1.6.1

### Patch Changes

- [`f63d8db`](https://github.com/labd/commercetools-node-mock/commit/f63d8dbdae9dbfdc54131deb431dacae68a18af6) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Fix product projection get by id

## 1.6.0

### Minor Changes

- [#92](https://github.com/labd/commercetools-node-mock/pull/92) [`c53c2b4`](https://github.com/labd/commercetools-node-mock/commit/c53c2b4884f337e276d0d375cb00a2e4f03cbf20) Thanks [@demeyerthom](https://github.com/demeyerthom)! - Added logic for attribute groups

- [#95](https://github.com/labd/commercetools-node-mock/pull/95) [`957864d`](https://github.com/labd/commercetools-node-mock/commit/957864da3ddd35eba66ff3db6abac6b2d11604e3) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Fix implementation of the product projection query endpoint. This also fixes some issues with passing condition values as separate values (var.name)

## 1.5.0

### Minor Changes

- [`9de64b0`](https://github.com/labd/commercetools-node-mock/commit/9de64b098399484fc8b72ceb7a6650f423b96490) Thanks [@okkevandereijk](https://github.com/okkevandereijk)! - add setCustomField to customer

### Patch Changes

- [`131ef6c`](https://github.com/labd/commercetools-node-mock/commit/131ef6c76eec3438950c69c5af33a469e3483bfe) Thanks [@okkevandereijk](https://github.com/okkevandereijk)! - fix: remove general error from customer

- [`acbba1f`](https://github.com/labd/commercetools-node-mock/commit/acbba1f6e4ad69617784ff313c60874f2f6d7d7d) Thanks [@okkevandereijk](https://github.com/okkevandereijk)! - update docker github actions, fix container build

## 1.4.0

### Minor Changes

- [`de55a18`](https://github.com/labd/commercetools-node-mock/commit/de55a1843e26af7f3565d5a77662a9c555bbeb1c) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Move to pure ESM module, we still export the CommonJS module too

### Patch Changes

- [`de55a18`](https://github.com/labd/commercetools-node-mock/commit/de55a1843e26af7f3565d5a77662a9c555bbeb1c) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Vendor both pratt and perplex dependencies to make them work with ESM

## 1.3.2

### Patch Changes

- [`9c01157`](https://github.com/labd/commercetools-node-mock/commit/9c011574d42512bd793030161bf9a336ebe4e2cb) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Attempt to fix perplex constructor error

## 1.3.1

### Patch Changes

- [`7528ac2`](https://github.com/labd/commercetools-node-mock/commit/7528ac24884f5a213274ba9c677b6ad62f2e518a) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Fix error related to perplex when used from ESM

## 1.3.0

### Minor Changes

- [`0f4cbbf`](https://github.com/labd/commercetools-node-mock/commit/0f4cbbf17de903a13b73df3c1281923c8c48281d) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Remove peerDependency for @commercetools/platform-sdk and make sure we only import types

- [`0f4cbbf`](https://github.com/labd/commercetools-node-mock/commit/0f4cbbf17de903a13b73df3c1281923c8c48281d) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Add support for Cart.changeLineItemQuantity

- [`0f4cbbf`](https://github.com/labd/commercetools-node-mock/commit/0f4cbbf17de903a13b73df3c1281923c8c48281d) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Update most dependencies to latest version

### Patch Changes

- [`0f4cbbf`](https://github.com/labd/commercetools-node-mock/commit/0f4cbbf17de903a13b73df3c1281923c8c48281d) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Switch to using vitest instead of jest

## 1.2.0

### Minor Changes

- [`612de44`](https://github.com/labd/commercetools-node-mock/commit/612de441beb35bb75af55889cba2065d61bf27c4) Thanks [@davidweterings](https://github.com/davidweterings)! - Add shipping method localized name action

## 1.1.3

### Patch Changes

- [`c0d5850`](https://github.com/labd/commercetools-node-mock/commit/c0d5850518fa403034e3028ee82b118fabeb3807) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Move from lodash to lodash.isequal

## 1.1.2

### Patch Changes

- [#74](https://github.com/labd/commercetools-node-mock/pull/74) [`b521a4a`](https://github.com/labd/commercetools-node-mock/commit/b521a4a6dc42c1e97c61f0a6683ea7fe21636ddd) Thanks [@okkevandereijk](https://github.com/okkevandereijk)! - fix: use tsup onSuccess instead of nodemon

## 1.1.1

### Patch Changes

- [#72](https://github.com/labd/commercetools-node-mock/pull/72) [`d6b123b`](https://github.com/labd/commercetools-node-mock/commit/d6b123bdc6dfbccb3b4dc0b0791abdeb7a99bbea) Thanks [@okkevandereijk](https://github.com/okkevandereijk)! - fix: revert start script to old situation, running server

## 1.1.0

### Minor Changes

- [#70](https://github.com/labd/commercetools-node-mock/pull/70) [`2776347`](https://github.com/labd/commercetools-node-mock/commit/2776347c752c4682314f9b0cef6f6ae27b972d50) Thanks [@mikedebock](https://github.com/mikedebock)! -

  - Add addPrice product update action
  - Add changePrice product update action
  - Add removePrice product update action

## 1.0.0

### Major Changes

- [#68](https://github.com/labd/commercetools-node-mock/pull/68) [`7b74869`](https://github.com/labd/commercetools-node-mock/commit/7b74869689692b815e632a413b7a51d22fc76ed1) Thanks [@okkevandereijk](https://github.com/okkevandereijk)! - :warning: This is a major update dropping support for Node 14 and under.

  - Updated node to version 18
  - Updated pnpm to version 8
  - Enforce eslint with default library

## 0.14.1

### Patch Changes

- [`fc0f786`](https://github.com/labd/commercetools-node-mock/commit/fc0f78645c687a3ac103db1ee822b5c93a0ecb11) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Fix release process to build before publishing to npm

### Minor Changes

- [#62](https://github.com/labd/commercetools-node-mock/pull/62) [`d81b817`](https://github.com/labd/commercetools-node-mock/commit/d81b81780dd03c33596c0a4ab6bbf1b19b91484a) Thanks [@bala-goflink](https://github.com/bala-goflink)! - Add support for standalone-prices

## 0.13.0

### Minor Changes

- [`600a470`](https://github.com/labd/commercetools-node-mock/commit/600a470cbb8c89eef78e19f63efbe9a2fc17ebd8) Thanks [@mvantellingen](https://github.com/mvantellingen)! - Switch to using @changesets for releases

## 0.11.1 (2023-03-01)

- Store deleteDaysAfterCreation on project settings
- Add addExternalImage and removeImage product update actions

## 0.10.1 (2022-10-13)

- Various fixes to the internal type system

## 0.10.0 (2022-10-10)

- Implement update by key and delete by key support for all resources
- Added support for updating `authenticationMode` of a customer
- Improve handling of staged vs current product data for products
- Improve version identifier increments to match commercetools
- Refactor product projection to handle published vs non published products

## 0.9.1 (2022-09-08)

- Added boolean parsing logic for predicates.

## 0.9.0 (2022-08-23)

- Include `key`, `description` and `metaDescription` when converting product to product projection
- Add support for updating transitions in state
- Set fractionDigits for money based on currency code
- Improve logic to mask secret values in resources

## 0.8.0 (2022-07-27)

- Implement experimental support for facets in the product projection search.

## 0.7.2 (2022-07-26)

- Add support for multiple RANGE() clauses in the product projection endpoint.

## 0.7.1 (2022-07-25)

- Fix a packaging error in the GitHub workflow. The artifact for version 0.7.0 didn't contain the bundled output files.

## 0.7.0 (2022-07-25)

- Rewrite the mock implementation of the product projection search endpoint to work with products created via the product endpoint. This also adds support for multiple filters.
- Replace tsdx with tsup for building the library
- Drop support for Node 12 and add Node 18.
