- 环境为内置tomcat：
``` //配置tomcatHostAcess日志
        Boolean accessLogEnabled = Boolean.parseBoolean(
                accessLogConf.getProperty("tomcat.test.accesslog", "false"));
        //是否开启日志
        if (accessLogEnabled) {
            AccessLogValve alv = new AccessLogValve();
            String accessLogDir = appRoot + File.separatorChar 
                    + accessLogConf.getProperty("tomcat.test.accesslog.directory", "logs");
            alv.setDirectory(accessLogDir);
            alv.setPattern(accessLogConf.getProperty("tomcat.test.accesslog.pattern", "%h %l %u %t \"%r\" %S %s %b %I %D"));
            String accessLogName = accessLogConf.getProperty("tomcat.test.accesslog.filename", "localhost_access_log.log");
            String[] split = accessLogName.split("\\.");
            alv.setPrefix(split[0]);
            if(split.length>1){
                alv.setSuffix("."+split[1]);
            }else {
                alv.setSuffix(".log");
            }
            //设置日志是否每天根据时间创建新的日志文件
            alv.setRotatable(Boolean.parseBoolean(
                    accessLogConf.getProperty("tomcat.test.accesslog.rotatable", "true")));
            host.getPipeline().addValve(alv);
```
- [tomcat日志使用kayfa](https://www.cnblogs.com/dimmacro/p/5566480.html)