# AIGC 规则合并报告 - 2027-01-01

- 保留规则: **722** 条
- 去重删除: **171** 条
- 输出: `Cl_Ai.yaml` (Clash) / `Sg_Ai.domainset` (Surge DOMAIN-SET 高性能域名集, 696 条) + `Sg_Ai.list` (Surge RULE-SET classical 补充, 26 条) / `Ai_qx.list` (QuantumultX 原生, 其中跳过 1 条 QX 不支持的规则类型)
- mrs: `Cl_Ai_domain.mrs` (696 条域名规则) + `Cl_Ai_ipcidr.mrs` (7 条 IP 规则); 另有 19 条 (DOMAIN-KEYWORD/REGEX/IP-ASN/GEOIP) mrs 不支持, 仅在 yaml/list 中生效
- sing-box: `Sb_Ai.srs` (718 条规则, 二进制格式, 已生成) + `Sb_Ai.json` (JSON 源码格式); 另有 4 条 (IP-ASN/GEOIP) sing-box 规则集不支持, 仅在 yaml/list 中生效

## 来源文件统计

| 来源 | 贡献规则数 |
| --- | --- |
| Cl_Ai.yaml | 697 |
| 03_AIGC.list | 24 |
| Sg_Ai.domainset | 1 |

## 去重明细

| 被删除规则 | 原因 |
| --- | --- |
| DOMAIN,ai.developer.meta.com | 被 DOMAIN-SUFFIX,meta.com 覆盖 |
| DOMAIN,aicode.clients.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN,aicode.clients6.google.com | 被 DOMAIN-SUFFIX,clients6.google.com 覆盖 |
| DOMAIN,aicode.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,aida.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,aigc.s3.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN,aisandbox-pa-webchannel.clients6.google.com | 被 DOMAIN-SUFFIX,clients6.google.com 覆盖 |
| DOMAIN,aisandbox-pa.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,aistudio.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN,alkalicore-pa.clients.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN,alkalicore-pa.clients6.google.com | 被 DOMAIN-SUFFIX,clients6.google.com 覆盖 |
| DOMAIN,alkalimakersuite-pa.clients.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN,alkalimakersuite-pa.clients6.google.com | 被 DOMAIN-SUFFIX,clients6.google.com 覆盖 |
| DOMAIN,alkalimakersuiteapplets.pa.clients.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN,alkalimakersuiteapplets.pa.clients6.google.com | 被 DOMAIN-SUFFIX,clients6.google.com 覆盖 |
| DOMAIN,anthropic.auth0.com | 被 DOMAIN-SUFFIX,auth0.com 覆盖 |
| DOMAIN,antigravity-pa.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,antigravity.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,api.cloudflare.com | 被 DOMAIN-SUFFIX,cloudflare.com 覆盖 |
| DOMAIN,api.githubcopilot.com | 被 DOMAIN-SUFFIX,githubcopilot.com 覆盖 |
| DOMAIN,api.groq.com | 被 DOMAIN-SUFFIX,groq.com 覆盖 |
| DOMAIN,api.jetbrains.ai | 被 DOMAIN-SUFFIX,jetbrains.ai 覆盖 |
| DOMAIN,api.statsig.com | 被 DOMAIN-SUFFIX,statsig.com 覆盖 |
| DOMAIN,api.together.xyz | 被 DOMAIN-SUFFIX,together.xyz 覆盖 |
| DOMAIN,apple-relay.cloudflare.com | 被 DOMAIN-SUFFIX,cloudflare.com 覆盖 |
| DOMAIN,appsgenaiserver-pa.clients.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN,appsgenaiserver-pa.clients6.google.com | 被 DOMAIN-SUFFIX,clients6.google.com 覆盖 |
| DOMAIN,appsgenaiserver-pa.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,arpeggi-prod-public.s3.us-west-2.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN,asia-northeast1-texttospeech.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,asia-southeast1-texttospeech.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,auth.grazie.ai | 被 DOMAIN-SUFFIX,grazie.ai 覆盖 |
| DOMAIN,auth.meta.com | 被 DOMAIN-SUFFIX,meta.com 覆盖 |
| DOMAIN,aws-language-servers.us-east-1.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN,aws-toolkit-language-servers.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN,bard.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN,bridge.claudeusercontent.com | 被 DOMAIN-SUFFIX,claudeusercontent.com 覆盖 |
| DOMAIN,cdn.workos.com | 被 DOMAIN-SUFFIX,workos.com 覆盖 |
| DOMAIN,challenges.cloudflare.com | 被 DOMAIN-SUFFIX,cloudflare.com 覆盖 |
| DOMAIN,chat.openai.com.cdn.cloudflare.net | 被 DOMAIN-SUFFIX,openai.com.cdn.cloudflare.net 覆盖 |
| DOMAIN,client-api.arkoselabs.com | 被 DOMAIN-SUFFIX,arkoselabs.com 覆盖 |
| DOMAIN,client-telemetry.us-east-1.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN,cloud.zed.dev | 被 DOMAIN-SUFFIX,zed.dev 覆盖 |
| DOMAIN,cloudaicompanion.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,cloudcode-pa.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,codewhisperer.us-east-1.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN,cognito-identity.us-east-1.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN,console.groq.com | 被 DOMAIN-SUFFIX,groq.com 覆盖 |
| DOMAIN,content-firebaseappcheck.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,content-texttospeech.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,content-texttospeech.mtls.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,cp4.cloudflare.com | 被 DOMAIN-SUFFIX,cloudflare.com 覆盖 |
| DOMAIN,d-id-animations-prod.s3.us-west-2.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN,d-id-clips-prod.s3.us-west-2.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN,d-id-public-bucket.s3.us-west-2.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN,d-id-talks-prod.s3.us-west-2.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN,daily-cloudcode-pa.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,daily-cloudcode-pa.sandbox.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,desktop-release.codewhisperer.us-east-1.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN,developer.meta.com | 被 DOMAIN-SUFFIX,meta.com 覆盖 |
| DOMAIN,eu-texttospeech.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,europe-west2-texttospeech.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,firebaseappcheck.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,forwarder.workos.com | 被 DOMAIN-SUFFIX,workos.com 覆盖 |
| DOMAIN,frontend-apps-multi-region.workos.com | 被 DOMAIN-SUFFIX,workos.com 覆盖 |
| DOMAIN,gateway.ai.cloudflare.com | 被 DOMAIN-SUFFIX,ai.cloudflare.com 覆盖 |
| DOMAIN,geller-pa.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,gemini.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN,geminiweb-pa.clients.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN,geminiweb-pa.clients6.google.com | 被 DOMAIN-SUFFIX,clients6.google.com 覆盖 |
| DOMAIN,generativelanguage.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,graph.facebook.com | 被 DOMAIN-SUFFIX,facebook.com 覆盖 |
| DOMAIN,identitytoolkit.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,idetoolkits-hostedfiles.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN,imagine.meta.com | 被 DOMAIN-SUFFIX,meta.com 覆盖 |
| DOMAIN,integrate.api.nvidia.com | 被 DOMAIN-SUFFIX,api.nvidia.com 覆盖 |
| DOMAIN,jetski-webchannel.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,jules.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN,labstailwind.pa.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,lh3.googleusercontent.com | 被 DOMAIN-SUFFIX,googleusercontent.com 覆盖 |
| DOMAIN,llama.developer.meta.com | 被 DOMAIN-SUFFIX,meta.com 覆盖 |
| DOMAIN,makersuite.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN,northamerica-northeast1-texttospeech.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,notebooklm-pa.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,notebooklm.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN,notebooklm.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,o1158394.ingest.us.sentry.io | 被 DOMAIN-SUFFIX,sentry.io 覆盖 |
| DOMAIN,o207216.ingest.sentry.io | 被 DOMAIN-SUFFIX,sentry.io 覆盖 |
| DOMAIN,o207216.ingest.us.sentry.io | 被 DOMAIN-SUFFIX,sentry.io 覆盖 |
| DOMAIN,o33249.ingest.sentry.io | 被 DOMAIN-SUFFIX,sentry.io 覆盖 |
| DOMAIN,o33249.ingest.us.sentry.io | 被 DOMAIN-SUFFIX,sentry.io 覆盖 |
| DOMAIN,openai-api.arkoselabs.com | 被 DOMAIN-SUFFIX,arkoselabs.com 覆盖 |
| DOMAIN,openaicom.imgix.net | 被 DOMAIN-SUFFIX,imgix.net 覆盖 |
| DOMAIN,pay.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN,ppl-ai-file-upload.s3.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN,proactivebackend-pa.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,production-openaicom-storage.azureedge.net | 被 DOMAIN-SUFFIX,azureedge.net 覆盖 |
| DOMAIN,prompt-to-audio.lovable.app | 被 DOMAIN-SUFFIX,lovable.app 覆盖 |
| DOMAIN,q.us-east-1.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN,robinfrontend-pa.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,runway-static-assets.s3.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN,securetoken.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,server.codeium.com | 被 DOMAIN-SUFFIX,codeium.com 覆盖 |
| DOMAIN,server.self-serve.windsurf.com | 被 DOMAIN-SUFFIX,windsurf.com 覆盖 |
| DOMAIN,services.bingapis.com | 被 DOMAIN-SUFFIX,bingapis.com 覆盖 |
| DOMAIN,setup.workos.com | 被 DOMAIN-SUFFIX,workos.com 覆盖 |
| DOMAIN,specs.q.us-east-1.amazonaws.com | 被 DOMAIN-SUFFIX,q.us-east-1.amazonaws.com 覆盖 |
| DOMAIN,static.cloudflareinsights.com | 被 DOMAIN-SUFFIX,cloudflareinsights.com 覆盖 |
| DOMAIN,stitch.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,storage.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,telemetry.aws-language-servers.us-east-1.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN,texttospeech.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,texttospeech.mtls.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,us-central1-texttospeech.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,us-texttospeech.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN,waa-pa.clients6.google.com | 被 DOMAIN-SUFFIX,clients6.google.com 覆盖 |
| DOMAIN,weave.figma.com | 被 DOMAIN-SUFFIX,figma.com 覆盖 |
| DOMAIN,webchannel-alkalimakersuite-pa.clients.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN,webchannel-alkalimakersuite-pa.clients6.google.com | 被 DOMAIN-SUFFIX,clients6.google.com 覆盖 |
| DOMAIN,workos.imgix.net | 被 DOMAIN-SUFFIX,imgix.net 覆盖 |
| DOMAIN-SUFFIX,ai.cloudflare.com | 被 DOMAIN-SUFFIX,cloudflare.com 覆盖 |
| DOMAIN-SUFFIX,ai.meta.com | 被 DOMAIN-SUFFIX,meta.com 覆盖 |
| DOMAIN-SUFFIX,aicode.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN-SUFFIX,aidemos.meta.com | 被 DOMAIN-SUFFIX,meta.com 覆盖 |
| DOMAIN-SUFFIX,aiplatform.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN-SUFFIX,aisandbox-pa.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN-SUFFIX,aistudio.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN-SUFFIX,alkalimakersuite-pa.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN-SUFFIX,antigravity.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN-SUFFIX,api.statsig.com | 被 DOMAIN-SUFFIX,statsig.com 覆盖 |
| DOMAIN-SUFFIX,apis.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN-SUFFIX,bard.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN-SUFFIX,bedrock.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN-SUFFIX,business.gemini.google | 被 DOMAIN-SUFFIX,gemini.google 覆盖 |
| DOMAIN-SUFFIX,challenges.cloudflare.com | 被 DOMAIN-SUFFIX,cloudflare.com 覆盖 |
| DOMAIN-SUFFIX,chatgpt.livekit.cloud | 被 DOMAIN-SUFFIX,livekit.cloud 覆盖 |
| DOMAIN-SUFFIX,client-api.arkoselabs.com | 被 DOMAIN-SUFFIX,arkoselabs.com 覆盖 |
| DOMAIN-SUFFIX,clients4.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN-SUFFIX,clients6.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN-SUFFIX,cloudcode-pa.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN-SUFFIX,colab.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN-SUFFIX,colab.research.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN-SUFFIX,cp4.cloudflare.com | 被 DOMAIN-SUFFIX,cloudflare.com 覆盖 |
| DOMAIN-SUFFIX,developerprofiles.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN-SUFFIX,events.statsigapi.net | 被 DOMAIN-SUFFIX,statsigapi.net 覆盖 |
| DOMAIN-SUFFIX,firebaseinstallations.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN-SUFFIX,firefly.adobe.io | 被 DOMAIN-SUFFIX,adobe.io 覆盖 |
| DOMAIN-SUFFIX,flow.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN-SUFFIX,gateway.ai.cloudflare.com | 被 DOMAIN-SUFFIX,ai.cloudflare.com 覆盖 |
| DOMAIN-SUFFIX,geller-pa.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN-SUFFIX,gemini.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN-SUFFIX,generativelanguage.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN-SUFFIX,hermes-agent.nousresearch.com | 被 DOMAIN-SUFFIX,nousresearch.com 覆盖 |
| DOMAIN-SUFFIX,host.livekit.cloud | 被 DOMAIN-SUFFIX,livekit.cloud 覆盖 |
| DOMAIN-SUFFIX,jules.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN-SUFFIX,labs.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN-SUFFIX,makersuite.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN-SUFFIX,notebook.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN-SUFFIX,notebooklm.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN-SUFFIX,one.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN-SUFFIX,opal.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN-SUFFIX,openaiapi-site.azureedge.net | 被 DOMAIN-SUFFIX,azureedge.net 覆盖 |
| DOMAIN-SUFFIX,openaicom.imgix.net | 被 DOMAIN-SUFFIX,imgix.net 覆盖 |
| DOMAIN-SUFFIX,payments.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN-SUFFIX,proactivebackend-pa.googleapis.com | 被 DOMAIN-SUFFIX,googleapis.com 覆盖 |
| DOMAIN-SUFFIX,q.eu-central-1.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN-SUFFIX,q.us-east-1.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN-SUFFIX,sso.amazonaws.com | 被 DOMAIN-SUFFIX,amazonaws.com 覆盖 |
| DOMAIN-SUFFIX,stitch.google.com | 被 DOMAIN-SUFFIX,google.com 覆盖 |
| DOMAIN-SUFFIX,turn.livekit.cloud | 被 DOMAIN-SUFFIX,livekit.cloud 覆盖 |
| DOMAIN-SUFFIX,windsurf-telemetry.codeium.com | 被 DOMAIN-SUFFIX,codeium.com 覆盖 |

## 未能自动归类 (Others)

以下规则需人工归入厂商类别:
- DOMAIN,7h15.rul353t.1s.m4d3.by.sukk4w.skk.moe
- DOMAIN,ai-gateway.vercel.sh
- DOMAIN,api.inferera.com
- DOMAIN,apple-relay.fastly-edge.com
- DOMAIN,apple-relay.mask.apple-dns.net
- DOMAIN,ark.ap-southeast.bytepluses.com
- DOMAIN,cdn.growthbook.io
- DOMAIN,cdn.wanxai.com
- DOMAIN,commerce-api-sg.capcut.com
- DOMAIN,connect.facebook.net
- DOMAIN,cookieEl.style.display
- DOMAIN,cookieel.style.display
- DOMAIN,default.exp-tas.com
- DOMAIN,dnznrvs05pmza.cloudfront.net
- DOMAIN,edit-api-sg.capcut.com
- DOMAIN,firefly.adobe.com
- DOMAIN,frontier-sg.capcut.com
- DOMAIN,gspe1-ssl.ls.apple.com
- DOMAIN,images.higgs.ai
- DOMAIN,img-1336283408.cos.accelerate.myqcloud.com
- DOMAIN,kieai.redpandaai.co
- DOMAIN,meta-ohttp-config-prod.fastly-edge.com
- DOMAIN,meta-ohttp-relay-prod.fastly-edge.com
- DOMAIN,origin-tracker.githubusercontent.com
- DOMAIN,p16-dreamina-sign-sg.ibyteimg.com
- DOMAIN,p16-seeyou-sg.ibyteimg.com
- DOMAIN,p19-dreamina-sign-sg.ibyteimg.com
- DOMAIN,production.museai.com
- DOMAIN,q-developer-integration.us-east-1.api.aws
- DOMAIN,rh-hk-canvas-files.xiaoyaoyou.com
- DOMAIN,rh-hk-images.xiaoyaoyou.com
- DOMAIN,sf16-web-login-neutral.capcutstatic.com
- DOMAIN,sf16-web-tos-buz.capcutstatic.com
- DOMAIN,speech.azure.us
- DOMAIN,speech.microsoft.com
- DOMAIN,static-oiioii-sg.hogiai.cn
- DOMAIN,static.aiquickdraw.com
- DOMAIN,tempfile.aiquickdraw.com
- DOMAIN,tempfile.redpandaai.co
- DOMAIN,us-central1-xi-labs.cloudfunctions.net
- DOMAIN,v16-cc.capcut.com
- DOMAIN-SUFFIX,302.ai
- DOMAIN-SUFFIX,abacus.ai
- DOMAIN-SUFFIX,abtestvm-sg.bytedance.com
- DOMAIN-SUFFIX,acestudio.ai
- DOMAIN-SUFFIX,adobe.io
- DOMAIN-SUFFIX,ai.dev
- DOMAIN-SUFFIX,aihubmix.com
- DOMAIN-SUFFIX,aiva.ai
- DOMAIN-SUFFIX,akool.com
- DOMAIN-SUFFIX,ampworkers.com
- DOMAIN-SUFFIX,ant.dev
- DOMAIN-SUFFIX,antspace.dev
- DOMAIN-SUFFIX,apple-relay.fastly-edge.com
- DOMAIN-SUFFIX,apps.mzstatic.com
- DOMAIN-SUFFIX,arcads.ai
- DOMAIN-SUFFIX,arpeggi.io
- DOMAIN-SUFFIX,artificialanalysis.ai
- DOMAIN-SUFFIX,atlassian.com
- DOMAIN-SUFFIX,atmeta.com
- DOMAIN-SUFFIX,aws.dev
- DOMAIN-SUFFIX,awsapps.com
- DOMAIN-SUFFIX,awsstatic.com
- DOMAIN-SUFFIX,awswaf.com
- DOMAIN-SUFFIX,base44.app
- DOMAIN-SUFFIX,base44.com
- DOMAIN-SUFFIX,beatoven.ai
- DOMAIN-SUFFIX,blackbox.ai
- DOMAIN-SUFFIX,boomy.com
- DOMAIN-SUFFIX,byteoversea.com
- DOMAIN-SUFFIX,chatbotclaude.com
- DOMAIN-SUFFIX,claicode.com
- DOMAIN-SUFFIX,cody.dev
- DOMAIN-SUFFIX,commandcode.ai
- DOMAIN-SUFFIX,composio.dev
- DOMAIN-SUFFIX,console.aws.a2z.com
- DOMAIN-SUFFIX,creatify.ai
- DOMAIN-SUFFIX,cue.im
- DOMAIN-SUFFIX,customvoice.api.speech.microsoft.com
- DOMAIN-SUFFIX,deepl.com
- DOMAIN-SUFFIX,deeplusercontent.com
- DOMAIN-SUFFIX,domoai.app
- DOMAIN-SUFFIX,domoai.com
- DOMAIN-SUFFIX,dreamina.capcut.com
- DOMAIN-SUFFIX,dubverse.ai
- DOMAIN-SUFFIX,dupdub.com
- DOMAIN-SUFFIX,eigent.ai
- DOMAIN-SUFFIX,elevenmusic.io
- DOMAIN-SUFFIX,facebook.com
- DOMAIN-SUFFIX,fal.media
- DOMAIN-SUFFIX,fal.run
- DOMAIN-SUFFIX,falrun.com
- DOMAIN-SUFFIX,fbcdn.net
- DOMAIN-SUFFIX,firefly.adobe.com
- DOMAIN-SUFFIX,fish.audio
- DOMAIN-SUFFIX,flora.ai
- DOMAIN-SUFFIX,florafauna.ai
- DOMAIN-SUFFIX,flova.ai
- DOMAIN-SUFFIX,flowmusic.app
- DOMAIN-SUFFIX,freepik.com
- DOMAIN-SUFFIX,gemma.ai
- DOMAIN-SUFFIX,genspark.ai
- DOMAIN-SUFFIX,google.ai
- DOMAIN-SUFFIX,gspe1-ssl.ls.apple.com
- DOMAIN-SUFFIX,hailuoai.video
- DOMAIN-SUFFIX,happyhorse.com
- DOMAIN-SUFFIX,happywan.com
- DOMAIN-SUFFIX,interaction.co
- DOMAIN-SUFFIX,interface.feedback
- DOMAIN-SUFFIX,jina.ai
- DOMAIN-SUFFIX,kie.ai
- DOMAIN-SUFFIX,kits.ai
- DOMAIN-SUFFIX,kitsstorage.com
- DOMAIN-SUFFIX,kling.ai
- DOMAIN-SUFFIX,komo.ai
- DOMAIN-SUFFIX,lcicat.org
- DOMAIN-SUFFIX,lcicollections.org
- DOMAIN-SUFFIX,lepton.ai
- DOMAIN-SUFFIX,lf3-static.bytednsdoc.com
- DOMAIN-SUFFIX,linear.app
- DOMAIN-SUFFIX,link.com
- DOMAIN-SUFFIX,llamameta.net
- DOMAIN-SUFFIX,lmarena.ai
- DOMAIN-SUFFIX,loudly.com
- DOMAIN-SUFFIX,loudme.ai
- DOMAIN-SUFFIX,ltx.io
- DOMAIN-SUFFIX,ltx.studio
- DOMAIN-SUFFIX,mcpservertest.online
- DOMAIN-SUFFIX,metaaiusercontent.com
- DOMAIN-SUFFIX,metaaivm.com
- DOMAIN-SUFFIX,mindstudio.ai
- DOMAIN-SUFFIX,mirage.app
- DOMAIN-SUFFIX,modelcontextprotocol.com
- DOMAIN-SUFFIX,modelcontextprotocol.io
- DOMAIN-SUFFIX,modelcontextprotocol.net
- DOMAIN-SUFFIX,modelcontextprotocol.org
- DOMAIN-SUFFIX,mubert.com
- DOMAIN-SUFFIX,mureka.ai
- DOMAIN-SUFFIX,muse.ai
- DOMAIN-SUFFIX,musicgpt.com
- DOMAIN-SUFFIX,muthos.com
- DOMAIN-SUFFIX,myclaw.ai
- DOMAIN-SUFFIX,noiz.ai
- DOMAIN-SUFFIX,notebook.google
- DOMAIN-SUFFIX,novita.ai
- DOMAIN-SUFFIX,oiioii.ai
- DOMAIN-SUFFIX,oiioii.art
- DOMAIN-SUFFIX,oiioii.tv
- DOMAIN-SUFFIX,opus.pro
- DOMAIN-SUFFIX,pixverse.ai
- DOMAIN-SUFFIX,poke.com
- DOMAIN-SUFFIX,pollo.ai
- DOMAIN-SUFFIX,prelude.dev
- DOMAIN-SUFFIX,producer.ai
- DOMAIN-SUFFIX,px-cloud.net
- DOMAIN-SUFFIX,qwen.ai
- DOMAIN-SUFFIX,qwen.com
- DOMAIN-SUFFIX,qwenlm.ai
- DOMAIN-SUFFIX,rask.ai
- DOMAIN-SUFFIX,repl.co
- DOMAIN-SUFFIX,repl.it
- DOMAIN-SUFFIX,riffusion.com
- DOMAIN-SUFFIX,runninghub.ai
- DOMAIN-SUFFIX,runway.com
- DOMAIN-SUFFIX,seaart.ai
- DOMAIN-SUFFIX,seaart.me
- DOMAIN-SUFFIX,searchgpt.com
- DOMAIN-SUFFIX,sf16-short-sg.bytedapm.com
- DOMAIN-SUFFIX,sillylittleguy.org
- DOMAIN-SUFFIX,simular.ai
- DOMAIN-SUFFIX,skyreels.ai
- DOMAIN-SUFFIX,slack.com
- DOMAIN-SUFFIX,slashy.com
- DOMAIN-SUFFIX,sonauto.ai
- DOMAIN-SUFFIX,soundraw.io
- DOMAIN-SUFFIX,spacexsi.com
- DOMAIN-SUFFIX,stableaudio.com
- DOMAIN-SUFFIX,starling.zijieapi.com
- DOMAIN-SUFFIX,stytch.com
- DOMAIN-SUFFIX,submagic.co
- DOMAIN-SUFFIX,submagic.pro
- DOMAIN-SUFFIX,syntx.ai
- DOMAIN-SUFFIX,tabbit.ai
- DOMAIN-SUFFIX,tdacestudio.com
- DOMAIN-SUFFIX,thinkingmachines.ai
- DOMAIN-SUFFIX,topview.ai
- DOMAIN-SUFFIX,topviewai.app
- DOMAIN-SUFFIX,treblo.com
- DOMAIN-SUFFIX,tron-sg.bytelemon.com
- DOMAIN-SUFFIX,tts.speech.azure.us
- DOMAIN-SUFFIX,tts.speech.microsoft.com
- DOMAIN-SUFFIX,tunee.ai
- DOMAIN-SUFFIX,tunee.net
- DOMAIN-SUFFIX,typecast.ai
- DOMAIN-SUFFIX,typesafe.ai
- DOMAIN-SUFFIX,undetectable.ai
- DOMAIN-SUFFIX,vellum.ai
- DOMAIN-SUFFIX,vibes.ai
- DOMAIN-SUFFIX,vidnoz.com
- DOMAIN-SUFFIX,vidu.com
- DOMAIN-SUFFIX,vidu.studio
- DOMAIN-SUFFIX,voice.speech.microsoft.com
- DOMAIN-SUFFIX,wan.video
- DOMAIN-SUFFIX,wavespeed.ai
- DOMAIN-SUFFIX,weavy.ai
- DOMAIN-SUFFIX,withpersona.com
- DOMAIN-SUFFIX,workbuddy.ai
- IP-ASN,401518
- IP-CIDR,129.146.3.78/32
- IP-CIDR,199.47.142.0/23
- IP-CIDR6,2604:f20::/32

## 已排除的非 AI 规则 (支付类黑名单)

共 30 条命中排除黑名单(PayPal 家族/通用支付 SaaS), 未纳入输出:

- DOMAIN-SUFFIX,stripe.com  <- 00_Ai.yaml
- DOMAIN,js.stripe.com  <- 03_AIGC.list
- DOMAIN-SUFFIX,crixet.com  <- 03_AIGC.list
- DOMAIN-SUFFIX,oystermercury.top  <- 03_AIGC.list
- DOMAIN-SUFFIX,pool.ntp.org  <- 03_AIGC.list
- DOMAIN-SUFFIX,braintree-api.com  <- 05_OverseasAI.list
- DOMAIN-SUFFIX,braintreegateway.com  <- 05_OverseasAI.list
- DOMAIN-SUFFIX,braintreepayments.com  <- 05_OverseasAI.list
- DOMAIN-SUFFIX,chargebee.com  <- 05_OverseasAI.list
- DOMAIN-SUFFIX,checkout.com  <- 05_OverseasAI.list
- DOMAIN-SUFFIX,fastspring.com  <- 05_OverseasAI.list
- DOMAIN-SUFFIX,getbraintree.com  <- 05_OverseasAI.list
- DOMAIN-SUFFIX,id.me  <- 05_OverseasAI.list
- DOMAIN-SUFFIX,lemonsqueezy.com  <- 05_OverseasAI.list
- DOMAIN-SUFFIX,paddle.com  <- 05_OverseasAI.list
- DOMAIN-SUFFIX,paypal.com  <- 05_OverseasAI.list
- DOMAIN-SUFFIX,paypal.me  <- 05_OverseasAI.list
- DOMAIN-SUFFIX,paypalobjects.com  <- 05_OverseasAI.list
- DOMAIN-SUFFIX,qpoe.com  <- 05_OverseasAI.list
- DOMAIN-SUFFIX,sheerid.com  <- 05_OverseasAI.list
- DOMAIN-SUFFIX,venmo.com  <- 05_OverseasAI.list
- DOMAIN-KEYWORD,paypal  <- 05_OverseasAI.list
- DOMAIN-KEYWORD,stripe  <- 05_OverseasAI.list
- IP-ASN,14061  <- 05_OverseasAI.list
