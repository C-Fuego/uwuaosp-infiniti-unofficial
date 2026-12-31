# uwuaosp-infiniti-unofficial

uwuaosp Infiniti 非官方 OTA/镜像发布仓库。

## 17.0.205

分卷压缩包（需全部下载到同一目录后一起解压）：

- uwu_infiniti-ota-17.0.205-user.z01
- uwu_infiniti-ota-17.0.205-user.zip

## 内核源码

对应 uwu_infiniti 17.0.205 的内核源码：

- `uwu_infiniti-kernel-source-17.0.205.tar.xz`
- SHA-256：`17cb76d404c45535d522a167477ecc353372ded8d4f5b37564720ea61c6d62d2`
- 校验文件：`SHA256SUMS`

```bash
curl -LO https://github.com/C-Fuego/uwuaosp-infiniti-unofficial/releases/download/17.0.205/uwu_infiniti-kernel-source-17.0.205.tar.xz
curl -LO https://github.com/C-Fuego/uwuaosp-infiniti-unofficial/releases/download/17.0.205/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
tar -xJf uwu_infiniti-kernel-source-17.0.205.tar.xz
```
