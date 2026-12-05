# Case Study 4 -- product URLs (Team 12)

GCP:   https://genre-api-pzputmgawa-uc.a.run.app
Azure: https://genre-api.politehill-0ba96f06.westus2.azurecontainerapps.io
AWS:   http://genre-cs4-alb-530348462.us-east-2.elb.amazonaws.com

All three were re-verified on 2026-12-04: the Gradio UI loads (HTTP 200) and
an audio upload through `/analyze_music` returns a genre, confidence, prompt
and image. Image generation currently uses the static fallback tier on all
three (the deployed HF token is rejected with 401) -- see "Image generation"
in CS4_STATUS.md. GCP and Azure scale to zero, so the first request after
idle is slower. AWS runs one always-on Fargate task behind an ALB.

## What goes in the Sheet (Case Study 4 tab, Team 12 row)
- GCP product link:   https://genre-api-pzputmgawa-uc.a.run.app
- Azure product link: https://genre-api.politehill-0ba96f06.westus2.azurecontainerapps.io
- AWS product link:   http://genre-cs4-alb-530348462.us-east-2.elb.amazonaws.com
