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