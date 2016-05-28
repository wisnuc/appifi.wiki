Appifi提供JSON格式的Docker配置文件；涵盖单镜像应用和多镜像应用；

配置文件需要能够identify已经安装的container，哪些是由Appifi创建的，哪些不是（有可能是用户手工创建），可使用Labels

（有可能）配置文件包含镜像tag，能检查出是否已有镜像文件；

（有可能）配置文件包含镜像ID，能检查出是否已有镜像文件；

原则上，使用指定目录作为Volume；

多镜像应用使用Group显示微服务状态；

有app图标和组图标

组的启动顺序如何解决？能否直接使用Compose逻辑？

# Definition (Draft)

(js object, not json)
```
{
  appname: 'owncloud',
  components: [
    {
      name: 'owncloud',
      namespace: 'library',
      imageLink: 'xxxxx', if not started http, local; otherwise, remote
      tag: 'latest', probably
      repo: {
        
      },
      configOverlay: (true or false, if true, deep merge with default)
      config
    },
  ]
}
```

# Installation State (Single Component Application)

Not Installed (include partly installed), Installing, Installed, (Broken? what's the difference from partly installed), Update Available (???) 

1. Image exists (???)
2. Corresponding Container exists, with label : appifi_${namespace}_${name} as identifier

# container label

```
key: appifi-signature
value: json string
```