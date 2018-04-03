一、证书安装 


安装证书生成工具 cfssl ：

mkdir -p kube/ssl

wget https://pkg.cfssl.org/R1.2/cfssl_linux-amd64
wget https://pkg.cfssl.org/R1.2/cfssljson_linux-amd64
wget https://pkg.cfssl.org/R1.2/cfssl-certinfo_linux-amd64
chmod +x cfssl_linux-amd64 cfssljson_linux-amd64 cfssl-certinfo_linux-amd64
mv cfssl_linux-amd64 /usr/local/bin/cfssl
mv cfssljson_linux-amd64 /usr/local/bin/cfssljson
mv cfssl-certinfo_linux-amd64 /usr/local/bin/cfssl-certinfo

上传 certificate.sh 到 kube/ssl 
生成证书模板文件 cfssl print-defaults config>config.json  
生成请求颁发证书的文件  cfssl print-defaults csr>csr.json

certificate.sh  字段中 server-csr.json 将其中的hosts 中不要的删除有几台机就加几个ip，该加的域名就加
    "hosts": [
      "127.0.0.1",
      "192.168.122.3",
      "10.10.10.1",
      "kubernetes",
      "kubernetes.default",
      "kubernetes.default.svc",
      "kubernetes.default.svc.cluster",
      "kubernetes.default.svc.cluster.local"
    ],

改好后运行 certificate.sh 生成所需证书。
删除非.pem 的其它文件   ls | grep -v pem | xargs -i rm {}





