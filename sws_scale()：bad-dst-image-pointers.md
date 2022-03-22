```
int sws_scale(struct SwsContext *c, const uint8_t *const srcSlice[],
              const int srcStride[], int srcSliceY, int srcSliceH,
              uint8_t *const dst[], const int dstStride[]);
```

### 原因：
sws_scale最后两个参数的内存未分配

```
//检查
if (!check_image_pointers(srcSlice, c->srcFormat, srcStride)) {
    av_log(c, AV_LOG_ERROR, "bad src image pointers\n");
    return 0;
}
if (!check_image_pointers((const uint8_t* const*)dst, c->dstFormat, dstStride)) {
    av_log(c, AV_LOG_ERROR, "bad dst image pointers\n");
    return 0;
}
```

### 解决办法：
给 pict 分配具体的空间
```
AVFrame *pict = av_frame_alloc();
av_image_alloc(pict->data, pict->linesize, v_width, v_height, AV_PIX_FMT_YUV420P, 1);
```

* 注：sws_getContext的参数和sws_scale的参数要保持一致