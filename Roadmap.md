# The OpenPAI Roadmap 2019
We typically look out 6 to 12 months and establish topics we want to work on. As we go we learn and our assessment of some of the topics listed changes. Thus, we may add or drop topics as we go.

We describe some initiatives as "investigations" which means our goal in the next few months is to better understand the problem and potential solutions before scheduling actual feature work. Once an investigation is done, we will update our plan, either deferring the initiative or committing to it.

As always, we will listen to your feedback and adapt our plans if needed.

## Themes
Our roadmap covers the following themes:
* **Usability**: Simple and just enough UX for data scientists, researchers and students
* **Manageability**: Fluent installation, upgrade and maintenance experience for IT admin
* **Operation-ability**: Easy to use metrics for Operations to understand the resources usage 
* **Debugability**: Easy to understand and use experience for debugging the training jobs 

## Usability
- [ ] Instead of setting the GPU/memory/core manually and separately, PAI expose simple SKUs that are available in this PAI instance for user to select [#2062](https://github.com/Microsoft/pai/issues/2062) @debuggy @qfyin 
- [ ] Provide filters for jobs list page [#302](https://github.com/Microsoft/pai/issues/302) @Gerhut 
- [ ] Refine Job detail page [#2211](https://github.com/Microsoft/pai/issues/2211) @sunqinzheng @qfyin 

## Debuggability
- [ ] Better Job Debugging Experience for End Users [#2210](https://github.com/Microsoft/pai/issues/2210) @ydye

## Manageability
- [ ] Detect and alert for unhealthy GPU [#2192](https://github.com/Microsoft/pai/issues/2192) @mzmssg @xudifsd 
- [ ] Provide the ability to query all the jobs in a Node in PAI Web Portal [#2128](https://github.com/Microsoft/pai/issues/2128) @xudifsd
- [ ] Team wise storage management support [#2204](https://github.com/Microsoft/pai/issues/2204) @ydye @wangdian  
- [ ] Display resource utility per vc/queue metrics in grafana [#2208](https://github.com/Microsoft/pai/issues/2208) @xudifsd

## Installation and Upgrading Experience
- [ ] Backward compatible upgrading [#2212](https://github.com/Microsoft/pai/issues/2212) @hao1939
