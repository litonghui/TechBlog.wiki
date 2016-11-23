###常见奔溃：
#####1，ListView header footer 增加错误，数据为0时，不使用header和footer。
    java.lang.IndexOutOfBoundsException
    Invalid index 0, size is 0
    java.util.ArrayList.throwIndexOutOfBoundsException(ArrayList.java:255)
    java.util.ArrayList.get(ArrayList.java:308)
    android.widget.HeaderViewListAdapter.isEnabled(HeaderViewListAdapter.java:164)
    android.widget.ListView.dispatchDraw(ListView.java:3307)
    android.view.View.draw(View.java:15234)
    android.widget.AbsListView.draw(AbsListView.java:4110)