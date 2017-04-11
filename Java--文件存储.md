### Java 文件存储方法
#### 1.文件copy 方法，将现有文件copy 到指定文件路径。
            public void onFileCopy(File resource) {
                if (resource != null) {
                    InputStream inputStream;
                    OutputStream outputStream;
                    try {
                        inputStream = new FileInputStream(resource);
                        File dir = new File(BASEPATH);
                        if (!dir.exists())
                            dir.mkdirs();
                        String targetPath = new StringBuilder(BASEPATH).append(File.separator)
                                .append(resource.getName()).toString();
                        outputStream = new FileOutputStream(targetPath);
                        byte[] buffer = new byte[1024];
                        int read;
                        while ((read = inputStream.read(buffer)) != -1) {
                            outputStream.write(buffer, 0, read);
                        }
                        inputStream.close();
                        outputStream.flush();
                        outputStream.close();
                    } catch (FileNotFoundException e) {
                        e.printStackTrace();
                    } catch (IOException e) {
                        e.printStackTrace();
                    }
                }
            }
#### 2.文件下载到指定文件路径。(借助volley)
        NetworkRequest.getImageLoader().get(mImageEntity.image, new ImageLoader.ImageListener() {
            @Override
            public void onResponse(ImageLoader.ImageContainer imageContainer, boolean isImmediate) {
                Bitmap bitmap = imageContainer.getBitmap();
                if(bitmap!=null) {

                    try {                  
                        File dir = new File(BASEPATH);
                        if (!dir.exists())
                            dir.mkdirs();

                        String targetPath = BASEPATH+ File.separator;

                        File f = new File(targetPath, "1.png");

                        ByteArrayOutputStream bos = new ByteArrayOutputStream();
                        bitmap.compress(Bitmap.CompressFormat.PNG, 0 *//*ignored for PNG*//*, bos);
                        byte[] bitmapdata = bos.toByteArray();

                        FileOutputStream fos = null;

                        fos = new FileOutputStream(f);
                        fos.write(bitmapdata);
                        fos.flush();
                        fos.close();
                    } catch (FileNotFoundException e) {
                        e.printStackTrace();
                    } catch (IOException e) {
                        e.printStackTrace();
                    }
                }
            }

            @Override
            public void onErrorResponse(VolleyError error) {

            }
        });*/