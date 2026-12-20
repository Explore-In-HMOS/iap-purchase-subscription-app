# In App Purchase (IAP) Order / Subscription Application

HarmonyOS smart watch app that demonstrates IAP Kit purchase flows. After a splash screen, a menu opens five screens: consumables (credit packs), non-consumables (Remove Ads, Pro Features, Premium Pack), auto-renewable subscriptions (weekly, monthly, yearly, lifetime), non-renewing passes (1 to 12 months) and purchase history. Each product screen queries product details, starts `createPurchase`, decodes the returned JWS and calls `finishPurchase` when the order needs it; history pages through `queryPurchases`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` in every module |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a singleton `NavPathStack`, MVVM per feature (state, view, view model) |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | IAP Kit (`iap.queryProducts`, `createPurchase`, `finishPurchase`, `queryPurchases`, `queryEnvironmentStatus`, `isSandboxActivated`, `showManagedSubscriptions`; the last three are wrapped in `IapManager` but no screen calls them), ArkTS (`util.Base64Helper`, `TextDecoder` for JWS), Ability Kit, Basic Services Kit, ArkUI, Performance Analysis Kit |
| Permissions | `ohos.permission.INTERNET` |
| Modules | `entry` (HAP), `core`, `uikit`, `splash`, `history`, `subsauto`, `subsnonauto` (HSP, `type: shared`), `consumable`, `nonconsumable`, `menu` (HAR); local `file:` dependencies in `oh-package.json5` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host and `routeMap` for all feature views |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Sets `AbilityContextProvider` in `onForeground`, clears it in `onBackground`/`onDestroy` |
| `entry/src/main/module.json5` | `client_id` and `app_id` metadata, permissions |
| `core/src/main/ets/iap/IapManager.ets` | IAP wrapper, error mapping to `IapDomainError`, JWS order and subscription handling |
| `core/src/main/ets/iap/models/` | Product, purchase order, subscription status and renewal payload models |
| `core/src/main/ets/utils/ProductManager.ets` | Product IDs, titles, icons per product type |
| `core/src/main/ets/utils/JwsUtil.ets` | Base64url decode of the JWS payload (no signature check) |
| `core/src/main/ets/base/BasePurchaseViewModel.ets` | Shared purchase flow for feature view models |
| `core/src/main/ets/navigation/` | `NavigationManager` singleton and route names |
| `uikit/src/main/ets/components/` | `ProductCard`, `ProductListComponent`, `ProductPageBody`, `ProductsBody`, `ProductTitle` |
| `feature/<name>/src/main/ets/` | `state/`, `view/`, `viewmodel/` per screen: `splash`, `menu`, `consumable`, `nonconsumable`, `subsauto`, `subsnonauto`, `history` |

## Before it runs

- Replace `client_id` and `app_id` in `entry/src/main/module.json5` with the values of your own app in AppGallery Connect, and set `bundleName` in `AppScope/app.json5` to that app's package name.
- Enable IAP for the app in AppGallery Connect and create products whose IDs match `ProductManager.ets` (`consumable1`-`4`, `nonConsumable1`-`3`, `autoRenewable1`-`4`, `NonRenewing1`-`4`) with the matching types.
- Sign with a profile from AppGallery Connect for that app (automatic signing is not enough for IAP); test with a sandbox test account signed in on the watch.
- `JwsUtil` only decodes the payload. Production apps must verify the JWS signature, ideally on a server.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install` for all local modules.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose; add a manual signing config with the AppGallery Connect certificate and profile.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch signed in to a Huawei ID. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- On the watch, subscription management and refunds are not supported (README "Not Supported on Watch"); do not build UI around `showManagedSubscriptions`.
- Feature modules depend only on `core` and `uikit`; keep cross-feature imports out.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or `agconnect-services.json`.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
