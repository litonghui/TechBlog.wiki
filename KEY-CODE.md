### 1，构建实例


`  private static NoOpDiskTrimmableRegistry sInstance = null;`

  `private NoOpDiskTrimmableRegistry() {`
  `}`

  `public static synchronized NoOpDiskTrimmableRegistry getInstance() {`
    `if (sInstance == null) {`
      `sInstance = new NoOpDiskTrimmableRegistry();`
    `}`
    `return sInstance;`
  `}`