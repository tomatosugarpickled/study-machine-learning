# 환경 설정

아나콘다(Anaconda) 기반으로 가상환경을 만들고 Jupyter 커널에 등록해서 사용한다.

## conda 기본 명령

```bash
conda --version
conda info
conda init
conda env list
conda list
```

## 가상환경 생성 / 진입 / 종료

```bash
conda create -n [가상환경이름] python=[버전]
conda activate [가상환경이름]
conda deactivate
```

## Jupyter 연결

```bash
pip install jupyter notebook
python -m ipykernel install --user --name [가상환경이름] --display-name "[커널 출력 이름]"
```

## 가상환경 / 커널 제거

```bash
jupyter kernelspec uninstall [커널이름]
conda remove --name [가상환경이름] --all
```

## 패키지 목록 내보내기 / 가져오기

```bash
pip list --format=freeze > requirements.txt
pip install -r [requirements.txt 경로]
```
