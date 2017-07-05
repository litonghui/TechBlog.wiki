#### 1,获取图片大小BitmapFactory.Options
     BitmapFactory.Options options = new BitmapFactory.Options();
     options.inJustDecodeBounds = true;
     Bitmap bmp = BitmapFactory.decodeFile(path, options);
     其中inJustDecodeBounds ,If set to true, the decoder will return null (no bitmap) 