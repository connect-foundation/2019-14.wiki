1. TLS 및 인증서 세팅

https://docs.docker.com/engine/security/https/

2. Docker daemon 세팅

docker 서비스 설정을 덮어씌워야한다.

```
sudo systemctl edit docker.service
```

위 명령을 통해서 간단하게 편집이 가능하다.

```
/usr/bin/dockerd 
--tlsverify 
--tlscacert=[절대 경로 위치]/.docker/ca.pem 
--tlscert=[절대 경로 위치]/.docker/server-cert.pem 
--tlskey=[절대 경로 위치]/.docker/server-key.pem 
-H tcp://0.0.0.0:2376 
-H fd:// --containerd=/run/containerd/containerd.sock 
-H unix:///var/run/docker.sock
```

tlsverify라는 옵션을 줘서 tls 인증을 사용할 수 있게 만들 수 있다.
위에서 꼭 들어가야하는 부분은 tls 인증서를 설정하는 부분과 tcp host를 설정해야한다.
