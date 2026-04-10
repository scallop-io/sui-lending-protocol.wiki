### 1. Rounding errors when the total supply is zero
Issue description:

Exploits rounding errors when the total supply is zero by repeatedly minting and redeeming sCoins in a loop. By strategically depositing 2^n - 1 assets and leveraging rounding down during share calculations, the attacker inflates the share price exponentially with each iteration. This results in an artificially high price for 1 of sCoin, while the supply remains at 1 and total deposits grow exponentially.

Possible solution:

When creating a new pool, ensure that one team member mints the sCoin first and then sends it to a dead address.

### 2. Interest truncation

Description:
Interest truncation occurs due to precision loss when the interest rate drops below a certain level. In such cases, the accrued interest may be truncated over a short period.

Solution: Increase the precision or round it up. (WIP: https://github.com/scallop-io/sui-lending-protocol/tree/18f7dbf8b339bfdff4e60a74800eb150c937f9cd)

### 3. Liquidation throws an error when the lending pool does not exist

Description:
The admin is expected to initialize the lending pool before creating the collateral pool. This is the standard operating procedure (SOP) followed by the team. As a result, this issue is not triggered in practice, since a lending pool always exists for any asset used as collateral. Additionally, this issue is already being addressed in a work-in-progress (WIP) update.

However, if the admin fails to initialize the lending pool, the liquidation process for that collateral pool will throw an error, as the corresponding lending pool does not exist.

### 4. Pools Without Oracle Support

In some cases, certain collateral or lending pools may exist without a price oracle registered in XOracle. These are typically pre-release or deprecated pools. Such pools usually have a 0 cap (no deposits allowed) or are no longer actively used.

Impact:
When performing actions such as borrowing, liquidation, or collateral withdrawal, if an obligation contains collateral or debt assets without a registered XOracle price, the transaction will fail. This is because these operations depend on valid oracle pricing.