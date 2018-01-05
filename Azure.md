## 反代 Google

扩展 - ReverseProxy

```               
<rewrite>
  <rules>
    <rule name="Proxy" stopProcessing="true">
      <match url="(.*)" />
      <action type="Rewrite" url="https://www.google.com.hk/{R:1}" />
    </rule>
  </rules>
</rewrite>         
```

## 定时任务

WEB作业