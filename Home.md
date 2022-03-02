Running on AWS

```
ami=Deep Learning AMI GPU PyTorch 1.10.0 (Amazon Linux 2) 20211115
instance-type=p2
storage=500GB
```

For tmux
```
printf '\ePtmux;\e\e[<u\e\\'
```

Make sure we use the correct Python version

```
$ conda create -n python386 python=3.8.6 

```

```
$ conda activate python386  && python --version
```

```
$ pip install torch torchvision  scikit-image
```