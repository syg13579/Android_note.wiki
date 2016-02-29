### Android Permissions
Android权限主要是指应用在运行时如果需要某些功能功能，如：获取网络，或者联系人信息，就需要给相应的应用在AndroidManifest.xml文件中赋予相应的权限声明，Android中有哪些权限呢？Android权限又分一般权限和危险权限，一般权限是指不涉及到用户隐私的权限，例如：获取网络权限等，危险权限，例如：获取相机 ，获取联系人信息等等，不仅仅需要在Manifest中声明，并且在还会弹出提示框让用户选择，如果用户同意了，才能获取到相应的权限。具体看官方文档[Android权限官方文档](http://developer.android.com/guide/topics/security/permissions.html)
### Android 6.0
随着Android6.0的发布和普及，开发者首先得熟悉android的一些变化，权限的应用也发生了一些变化。在android6.0之前在安装时用户得同意该应用所声明的所有权限，如果不同意该应用就安装不了，但android6.0之后，用户可以不同意一些权限，例如：一个单机应用，来获取你的地理位置，在安装的时候获取你的地理位置，我肯定是不同意的，
### Android6.0相关的API
在6.0之后Activity新增了checkSelfPermission（）和requestPermissions()和方法，用来检测是否拥有该权限和申请改权限，但为了兼容6.0之前的版本，android在v4包中的ContextCompat和ActivityCompat提供了同样的方法，
        //判断是否拥有该权限
        if (ContextCompat.checkSelfPermission(this,
                Manifest.permission.READ_CONTACTS)
                != PackageManager.PERMISSION_GRANTED) {

            // 为了更好的用户体验,Should we show an explanation?
            // 如果需要用户之前拒绝过该权限,则返回true,如果返回true则该给用户一个解释
            if (ActivityCompat.shouldShowRequestPermissionRationale(this,
                    Manifest.permission.READ_CONTACTS)) {
                // Show an expanation to the user *asynchronously* -- don't block
                // this thread waiting for the user's response! After the user
                // sees the explanation, try again to request the permission.
            } else {
                // No explanation needed, we can request the permission.
                ActivityCompat.requestPermissions(this,new String[]{Manifest.permission.READ_CONTACTS},CODE);
                // MY_PERMISSIONS_REQUEST_READ_CONTACTS is an
                // app-defined int constant. The callback method gets the
                // result of the request.
            }
        }

    @Override
    public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
        switch (requestCode) {
            case CODE: {
                // If request is cancelled, the result arrays are empty.
                if (grantResults.length > 0
                        && grantResults[0] == PackageManager.PERMISSION_GRANTED) {

                    // permission was granted, yay! Do the
                    // contacts-related task you need to do.

                } else {

                    // permission denied, boo! Disable the
                    // functionality that depends on this permission.
                }
                return;
            }

            // other 'case' lines to check for other
            // permissions this app might request
        }

    }
