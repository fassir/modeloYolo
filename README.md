


## Relatório da Atividade

Esta atividade foi realizada utilizando como referência principal o caderno `Tutorial_DarknetToColab.ipynb`, disponível neste repositório. O notebook detalha o passo a passo para criação da base de dados, configuração do ambiente no Google Colab, instalação dos pré-requisitos, compilação do Darknet e treinamento da rede YOLO.

Todas as etapas descritas abaixo seguem o fluxo e as recomendações do caderno citado.

### Etapas Realizadas

1. **Preparação do ambiente no Google Colab**
	- Configure o runtime do Colab para usar GPU: Menu > Runtime > Configure Runtime Type > GPU.
	- Monte o Google Drive para acessar arquivos:
	  ```python
	  from google.colab import drive
	  drive.mount('/content/gdrive')
	  ```

2. **Organização dos arquivos no Google Drive**
	- Crie uma pasta chamada `darknet` no seu Google Drive.
	- Sincronize essa pasta com seu computador usando Google Backup and Sync, se desejar.

3. **Rotulação das Imagens**
	- Rotule as imagens usando o software [LabelMe](http://labelme.csail.mit.edu/Release3.0/).
	- Alternativamente, utilize imagens já rotuladas do [COCO Dataset](https://cocodataset.org/#home).

4. **Verificação do CUDA**
	- Confira a versão do CUDA instalada no Colab:
	  ```python
	  !/usr/local/cuda/bin/nvcc --version
	  ```

5. **Instalação do cuDNN**
	- Baixe o arquivo `cudnn-10.0-linux-x64-v7.5.0.56.tgz` em [https://developer.nvidia.com/rdp/cudnn-archive](https://developer.nvidia.com/rdp/cudnn-archive), seção "Download cuDNN v7.5.0 (Feb 21, 2019), for CUDA 10.0", opção **cuDNN Library for Linux**.
	- Coloque o arquivo na pasta `darknet/cuDNN` do seu Google Drive.
	- Extraia e configure permissões:
	  ```python
	  !tar -xzvf gdrive/My\ Drive/darknet/cuDNN/cudnn-10.0-linux-x64-v7.5.0.56.tgz -C /usr/local/
	  !chmod a+r /usr/local/cuda/include/cudnn.h
	  ```

6. **Clonagem e compilação do Darknet**
	- Clone o repositório do Darknet e compile:
	  ```python
	  !git clone https://github.com/AlexeyAB/darknet.git
	  %cd darknet
	  !git checkout feature/google-colab
	  !make
	  !cp ./darknet /content/gdrive/My\ Drive/darknet/bin/darknet
	  ```
	- Nas execuções futuras, copie o binário já compilado do Drive para o ambiente local.

7. **Preparação dos arquivos de configuração e dados**
	- Certifique-se de que os arquivos de configuração (`obj.data`, `yolov3.cfg`, etc.) e os dados estejam na pasta correta do Google Drive.

8. **Treinamento da rede YOLO**
	- Execute o comando para iniciar o treinamento:
	  ```python
	  !./darknet detector train "/content/gdrive/My Drive/darknet/obj.data" "/content/gdrive/My Drive/darknet/yolov3.cfg" "/content/gdrive/My Drive/darknet/darknet53.conv.74" -dont_show
	  ```
	- Os pesos treinados serão salvos automaticamente no seu Google Drive a cada 100 iterações.

9. **Dicas de performance e troubleshooting**
	- Utilize o Google Drive para sincronizar pesos e backups.
	- Para datasets grandes, copie os arquivos para o ambiente local do Colab para acelerar o treinamento.
	- Consulte o notebook para dicas de configuração de arquivos, manipulação de paths e resolução de problemas comuns.

---

**Links úteis:**
- [LabelMe para rotulação](http://labelme.csail.mit.edu/Release3.0/)
- [YOLO - Darknet](https://pjreddie.com/darknet/yolo/)
- [COCO Dataset](https://cocodataset.org/#home)
- [Google Colab - Transfer Learning](https://colab.research.google.com/drive/1lTGZsfMaGUpBG4inDIQwIJVW476ibXk_#scrollTo=j0t221djS1Gk)
