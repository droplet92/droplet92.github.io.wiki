ec2-user privkey.pem permission denied

aws console: docker cp privkey.pem cia-nginx:/etc/ssl/private

cia-nginx: service nginx restart (안해도 접속 되면 그냥 ㄱ)

aws console: docker container restart cia-nginx
