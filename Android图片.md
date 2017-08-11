#### 1,获取图片大小BitmapFactory.Options
     BitmapFactory.Options options = new BitmapFactory.Options();
     options.inJustDecodeBounds = true;
     Bitmap bmp = BitmapFactory.decodeFile(path, options);
     其中inJustDecodeBounds ,If set to true, the decoder will return null (no bitmap) 
     使用这种方式获取图片大小原因是，不会产生多余的BitMap,通过options.outWidth  和 options.outHeigh 获取想要图片的高度。
#### 2,图片旋转ExifInterface,Android对图片处理旋转放法如下：
        ExifInterface exif;
        try {
            exif = new ExifInterface(filePath);
            int orientation = exif.getAttributeInt(
                    ExifInterface.TAG_ORIENTATION, 0);
            Matrix matrix = new Matrix();
            if (orientation == ExifInterface.ORIENTATION_ROTATE_90) {
                matrix.postRotate(90);
            } else if (orientation == ExifInterface.ORIENTATION_ROTATE_180) {
                matrix.postRotate(180);
            } else if (orientation == ExifInterface.ORIENTATION_ROTATE_180) {
                matrix.postRotate(270);
            }
            scaledBitmap = Bitmap.createBitmap(scaledBitmap, 0, 0,
                    scaledBitmap.getWidth(), scaledBitmap.getHeight(), matrix,
                    true);
        } catch (IOException e) {
            e.printStackTrace();
        }
#### 3,Bitmap 与 Byte 之间转换：
    public static byte[] BitmapToBytes(Bitmap bitmap){
        ByteArrayOutputStream stream = new ByteArrayOutputStream();
        bitmap.compress(Bitmap.CompressFormat.PNG,100,stream);
        return stream.toByteArray();
    }
    public static Bitmap BytesToBitmap(byte[]  bytes){
        return BitmapFactory.decodeByteArray(bytes, 0, bytes.length);  
    }