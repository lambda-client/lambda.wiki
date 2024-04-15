This mod supports multiple loaders

| Mod Loader  | Production | Development         | Supported Versions |
| ---------- | ----------- | ---------- | ------------------ |
| Forge                | ✅      | ✅                      | 1.20-1.20.4                         |
| Fabric               | ✅                      | ✅                    | 1.20-1.20.4                          |
| NeoForge             | ⏳       | ⏳                    | 1.20-1.20.4                        |
| Quilt                | ⏳                      | ⏳                    | 1.20-1.20.4                                   |

### Forge
**Dev**: `java.lang.Exception: Mod Loading has failed`

**Prod**: Mod loaded, Mixin loaded, GUI not working

### NeoForge
**Dev**: Mod not loading.

**Prod**:
```
java.lang.IllegalAccessError: class com.mojang.blaze3d.vertex.VertexBuffer tried to access private field com.mojang.blaze3d.systems.RenderSystem$AutoStorageIndexBuffer.name (com.mojang.blaze3d.vertex.VertexBuffer and com.mojang.blaze3d.systems.RenderSystem$AutoStorageIndexBuffer are in module minecraft@1.20.4 of loader 'TRANSFORMER' @345cbf40)
	at com.mojang.blaze3d.vertex.VertexBuffer.handler$zba000$lambda$onConfigureIndexBuffer(VertexBuffer.java:523) ~[client-1.20.4-20231207.154220-srg.jar%23173!/:?] {re:mixin,re:classloading,pl:mixin:APP:lambda.mixins.common.json:render.VertexBufferMixin from mod lambda,pl:mixin:A}
	at com.mojang.blaze3d.vertex.VertexBuffer.uploadIndexBuffer(VertexBuffer.java:89) ~[client-1.20.4-20231207.154220-srg.jar%23173!/:?] {re:mixin,re:classloading,pl:mixin:APP:lambda.mixins.common.json:render.VertexBufferMixin from mod lambda,pl:mixin:A}
```

### Quilt
**Dev**: `java.io.UncheckedIOException: java.nio.file.NoSuchFileException: /home/christian/Git/NeoLambda/quilt/build/resources/main/lambda.mixins.common.json`

**Prod**: `java.lang.RuntimeException: Could not execute entrypoint stage 'client_init' due to errors, provided by 'lambda'!`