# Original Deployment Pipeline
![Pipeline image](https://tyhoiq.by3301.livefilestore.com/y4mPbUbIzWNFx-Ed5riHClx-Pm1IWBXdlp_gxQrlVKXn9orpoaKK-1czn1o9G_LCX0l3rufbg2jBBk2NVsp9gu_ZL_nLZT1_Dysk1fr76inpUH4mz2HQ0EsND7kEU1NuDBH6IR6pO6_3kUk8jciy97Oi6Ctu3hAIE_fhs6r2YNSDtQdIbwdeQDkVrjs_Bpo2ytbQW_GdhZoa0tAD3NjpNloqg?width=647&height=830&cropmode=none)

## Summary
The original pipeline uses git branching and Azure's GitHub polling feature to serve its purpose.  Whenever a push is detected, Azure updates the appropriate web apps code.
 - development branch builds to the CI server - http://tokucinema-ci.azurewebsites.net/
 - master branch build to the production server - http://tokucinema.azurewebsites.net/