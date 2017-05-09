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