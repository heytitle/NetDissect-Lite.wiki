Running on AWS

```
ami=Deep Learning AMI GPU PyTorch 1.10.0 (Amazon Linux 2) 20211115
instance-type=p2
storage=500GB
```

For SSH and TMUX
```
printf '\ePtmux;\e\e[<u\e\\'

TERM=xterm-256color ssh ec2-user@IP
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