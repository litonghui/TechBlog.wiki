#### 1,获取图片大小BitmapFactory.Options
     BitmapFactory.Options options = new BitmapFactory.Options();
     options.inJustDecodeBounds = true;
     Bitmap bmp = BitmapFactory.decodeFile(path, options);
     其中inJustDecodeBounds ,If set to true, the decoder will return null (no bitmap) 
     使用这种方式获取图片大小原因是，不会产生多余的BitMap,通过options.outWidth  和 options.outHeigh 获取想要图片的高度。