定义pins.gradle如下
```

import com.android.manifmerger.Merger
import com.android.manifmerger.ManifestMerger2
import com.android.manifmerger.MergingReport
import com.android.utils.ILogger
import com.android.utils.StdLogger
import com.google.common.base.Charsets
import com.google.common.io.Files

buildscript {
  repositories {
    maven { url 'https://maven.aliyun.com/repository/public' }
    maven { url 'https://maven.aliyun.com/repository/google' }
    maven { url 'https://maven.aliyun.com/repository/jcenter' }
  }
  dependencies {
    classpath "com.android.tools.build:manifest-merger:26.2.1"
  }
}

ext{
  pinsManifestPaths=[];
}


//定义合并的方法
def mergeManifest = {mainManifestFile ->

  StdLogger.Level logLevel = StdLogger.Level.INFO;
  ILogger logger = new StdLogger(logLevel);

  ManifestMerger2.Invoker invoker = ManifestMerger2.newMerger(mainManifestFile, logger, ManifestMerger2.MergeType.APPLICATION);

  if(!pinsManifestPaths.isEmpty()){
    pinsManifestPaths.each {pinPath->
      println 'pinPath='+"$projectDir/$pinPath"
      invoker.addLibraryManifest(new File("$projectDir/$pinPath/AndroidManifest.xml"));
    }
  }
    //配置manifestPlaceholders
  //invoker.setPlaceHolderValues(variant.buildType.manifestPlaceholders)
  try {
    MergingReport merge = invoker.merge();
    if (merge.getResult().isSuccess()) {
      String mergedDocument = merge.getMergedDocument(MergingReport.MergedManifestKind.MERGED);
      if (mergedDocument != null) {
        if (mainManifestFile != null) {
          try {
            Files.asCharSink(mainManifestFile,Charsets.UTF_8).write(mergedDocument)
          } catch (IOException e) {
            throw new RuntimeException(e);
          }
        } else {
          System.out.println(mergedDocument);
        }
      }
    } else {
      for (MergingReport.Record record : merge.getLoggingRecords()) {
        System.err.println(record);
      }
    }
  } catch (ManifestMerger2.MergeFailureException e) {
    logger.error(e, "Exception while merging manifests");
  }
}


android {
  applicationVariants.all { variant ->
    def buildType = variant.buildType.name // Sets the current build type
    println 'buildType='+buildType
    variant.outputs.each { output ->
      //合并完后，二次合并P下面的manifest
      output.processManifest.doLast {
        def manifestOutFile = output.processManifest.manifestOutputDirectory
        println 'manifestOutFile='+manifestOutFile
        println 'buildType='+variant.buildType.name
        //获取当前buildType的manifestPlaceholders
        //Map<String, String> manifestPlaceholders=variant.buildType.manifestPlaceholders
        def curMainManifest="${manifestOutFile.path}/AndroidManifest.xml"
        mergeManifest(new File(curMainManifest))
        //p的Manifest需要Placeholders参与合并时，用这个
        //mergeManifestWithPlaceholders(curMainManifest,variant)
      }
    }
  }
}

```


在app的gradle中根据pins.gradle所在的路径引用，如

```
apply from: 'pins.gradle'
```

然后app的gradle中配置P工程的Manifest路径集合，如
```
pinsManifestPaths=['src/p1']
```

然后就可以愉快的玩耍了
