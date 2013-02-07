<pre>
ImageLoader |
			| - init(ImageLoaderConfiguration)
			| - displayImage(...)
			| - loadImage(...)
			| - getMemoryCache()
			| - clearMemoryCache()
			| - getDiscCache()
			| - clearDiscCache()
			| - pause()
			| - resume()
			| - stop()
			| - getLoadingUriForView(ImageView)
			| - cancelDisplayTask(ImageView)

MemoryCacheUtil |
				| - findCachedBitmapsForImageUri(...)
				| - findCacheKeysForImageUri(...)
				| - removeFromCache(...)

StorageUtils |
			 | - getCacheDirectory(Context)
			 | - getIndividualCacheDirectory(Context)
			 | - getOwnCacheDirectory(Context, String)

			 
ImageScaleType | NONE
			   | IN_SAMPLE_POWER_OF_2
			   | IN_SAMPLE_INT
			   | EXACTLY
			   | EXACTLY_STRETCHED

QueueProcessingType | FIFO
					| LIFO

FailReason | IO_ERROR
		   | OUT_OF_MEMORY
		   | UNKNOWN



ImageLoadingListener |
|					 | - onLoadingStarted()
|					 | - onLoadingFailed(FailReason)
|					 | - onLoadingComplete(Bitmap)
|					 | - onLoadingCancelled()
|---- SimpleImageLoadingListener

ImageDownloader
|---- URLConnectionImageDownloader
|---- HttpClientImageDownloader

BitmapDisplayer
|---- SimpleBitmapDisplayer
|---- FadeInBitmapDisplayer
|---- RoundedBitmapDisplayer
|---- FakeBitmapDisplayer

DiscCacheAware
|---- BaseDiscCache
	  |---- UnlimitedDiscCache
	  |---- LimitedDiscCache
	  |		|---- TotalSizeLimitedDiscCache
	  |		|---- FileCountLimitedDiscCache
	  |---- LimitedAgeDiscCache

MemoryCacheAware
|---- BaseMemoryCache
|	  |---- WeakMemoryCache
|	  |---- LimitedMemoryCache
|	  		|---- UsingFreqLimitedMemoryCache
|	  		|---- LRULimitedMemoryCache
|	  		|---- LargestLimitedMemoryCache
|	  		|---- FIFOLimitedMemoryCache
|---- LimitedAgeMemoryCache

FileNameGenerator
|---- HashCodeFileNameGenerator
|---- Md5FileNameGenerator

PauseOnScrollListener
</pre>