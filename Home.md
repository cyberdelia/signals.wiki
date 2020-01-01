## Part size calculations

The size of each part follow the same logic for [both upload and download](https://docs.aws.amazon.com/AmazonS3/latest/dev/optimizing-performance-guidelines.html#optimizing-performance-guidelines-get-range). It starts at 5MB, and grow up to 3.6GB to allow to upload up to 5TB, to match with [AWS S3 limits](https://docs.aws.amazon.com/AmazonS3/latest/dev/qfacts.html).


![size](https://user-images.githubusercontent.com/44535/71637075-8e221d80-2bef-11ea-9a79-db01e7b87bc7.png)

_Part size growth_

![sum](https://user-images.githubusercontent.com/44535/71637076-92e6d180-2bef-11ea-9335-88e36efa1a0b.png)

_Total size growth_
