#### 1. ScrollView嵌套RecyclerView 滑动卡顿问题
     mRecyclerView.setLayoutManager(new LinearLayoutManager(getActivity()) {
            /**
             * 重写此方法解决ScrollView嵌套RecyclerView滑动卡顿的问题
             */
            @Override
            public boolean canScrollVertically() {
                return false;
            }
      });
#### 2，TextView 长按文字出现系统的“复制”，”全选“等功能，需要xml中设置属性Android:textIsSelectable="true"，或者代码调用setTextIsSelectable(true);