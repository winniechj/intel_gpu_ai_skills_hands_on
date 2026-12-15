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

http://172.16.20.54:8881/lab?token=929e74c132f194b8ad279f9cda735446119ee557304321b7
http://172.16.20.54:8882/lab?token=309b32ea4a4272b98fef80134f14a6d185955ac41c59b19c
http://172.16.20.54:8883/lab?token=32fcb6b9d9a21a320704a309b99ca1fdf63415235c228d6f
http://172.16.20.54:8884/lab?token=cf39fdf9b1e59cea55eece4e34a31bcb9b5d8972b3eeff0e
http://172.16.20.54:8885/lab?token=efd70590aec0814bd8ac1fc47df10f8b17351d10c2ba9e0b
http://172.16.20.54:8886/lab?token=6ea0f37cc249062a05ba3be60daf54ac1aca6fcc7f808abc
http://172.16.20.54:8887/lab?token=97bc058cf2fd11fdd51887c20e2752a26b016c7a7b2c68a0
http://172.16.20.54:8888/lab?token=8dd9a6de8ccefe7905ff79c0769b816517e5e52c744e3a59




2. LLM Inference & Hands-on Lab with Intel AMX
updated the final notebook in github : https://github.com/intel-ai-tce/optimization-zone/blob/vllm_recipes/software/vllm/vllm-recipes-docker-aws-comparison.ipynb

Here are running notebook for trial.
GNR: http://ec2-35-92-131-70.us-west-2.compute.amazonaws.com:65535/lab?token=17b4c20ea1d07f64082923ce0ce3d5dbbb4e704b485a89a9
Turin : http://ec2-35-165-53-93.us-west-2.compute.amazonaws.com:65535/lab?token=97120019e6ad54d89cfb97659d0b6e2b1508905b90009752


3. GPU Solution - Intel GPU AI skill - 172.16.20.29  (B70)
https://github.com/winniechj/intel_gpu_ai_skills_hands_on/tree/main
script.html
