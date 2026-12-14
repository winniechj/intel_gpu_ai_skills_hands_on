# intel_gpu_ai_skills_hands_on
Hands-on Lab: 

Step 1:
連上forticlient vpn

Step 2:
ssh -L 8443:localhost:443 smc@172.16.20.54  (B200) Super123
ssh -L 8443:localhost:443 smci@172.16.20.29  (B70) 123456

Step 3: 
開啟以下jupyter notebook url

------------Scripts---------

1.Intel KV Shrink with DSA & QAT (172.16.20.54 B200)

https://github.com/intel-ai-tce/optimization-zone/blob/IAXL/software/vllm/intel-accel-for-llm/iaxl-qwen25-32b-benchmark.ipynb

If you are under SMC VPN, you can play with this notebook directly.

8 notebooks:
http://172.16.20.54:8881/lab?token=42f8d3e77e36e40a3bf58887636b48efd0733249ca1a910d
http://172.16.20.548882/lab?token=80d235c52b7789167fc86f05f5d52ec7938383fee77ecb70
http://172.16.20.54:8883/lab?token=3642ad03f3e3c5b791b2e3affe4cf34e844383ebc1a19c68
http://172.16.20.54:8884/lab?token=313f71c66a4611a45e21fe0037cc37b3432726c5c7c3203c
http://172.16.20.54:8885/lab?token=e95258664434ec6bf0681d84a176af3cc253fb06aaf086c0
http://172.16.20.54:8886/lab?token=fcb7faf2c95ec7d999ef9ea2bc1c4cbb21ce28796a3fdf6c
http://172.16.20.54:8887/lab?token=ca71f3d53e4e4a6dbb2745d8c04bff0fba1b2614cebfbd19
http://172.16.20.54:8888/lab?token=01002be4df47f7466a3d51f58299e2c00a3cb85ccb7662f7


2. LLM Inference & Hands-on Lab with Intel AMX
updated the final notebook in github : https://github.com/intel-ai-tce/optimization-zone/blob/vllm_recipes/software/vllm/vllm-recipes-docker-aws-comparison.ipynb

Here are running notebook for trial.
GNR: http://ec2-35-92-131-70.us-west-2.compute.amazonaws.com:65535/lab?token=17b4c20ea1d07f64082923ce0ce3d5dbbb4e704b485a89a9
Turin : http://ec2-35-165-53-93.us-west-2.compute.amazonaws.com:65535/lab?token=97120019e6ad54d89cfb97659d0b6e2b1508905b90009752


3. GPU Solution - Intel GPU AI skill - 172.16.20.29  (B70)
https://github.com/winniechj/intel_gpu_ai_skills_hands_on/tree/main
script.html
