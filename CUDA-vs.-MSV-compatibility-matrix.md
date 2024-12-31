| Visual C++       | CUDA v12.* | CUDA v11.6 | CUDA v10.1-11.5, v10.0 | CUDA v9.* | CUDA v8.0 | CUDA v7.* | CUDA v6.5 | CUDA v6.0 | CUDA v5.5 | CUDA v5.0 |
|-------------------|------------|------------|-------------------------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|
| Visual C++ 2022  | X          | X          |                         |           |           |           |           |           |           |           |
| Visual C++ 2019  | X          | X          |                         |           |           |           |           |           |           |           |
| Visual C++ 2017  | X          | X          | X                       | X         | X         |           |           |           |           |           |
| Visual C++ 2015  |            | X          | X                       | X         | X         |           |           |           |           |           |
| Visual C++ 2013  |            | X          | X                       | X         | X         | X         |           |           |           |           |
| Visual C++ 2012  |            | X          | X                       | X         | X         | X         | X         | X         |           |           |
| Visual C++ 2010  |            |            |                         | (X)       | X         | X         | X         | X         | X         | X         |
| Visual C++ 2008  |            |            |                         |           |           |           | X         | X         | X         | X         |


(X): deprecated, but still works

Also note that older GPUs (e.g., Geforce 400 series) can only be targetted using CUDA v9. In this case, you are restricted to Visual C++ 2012/2013/2015/2017.

| Visual Studio version | Download link                                      |
|-----------------------|----------------------------------------------------|
| 2012                  | [Download visual Studio 2012 community](http://download.microsoft.com/download/9/F/1/9F1DEA0F-97CC-4CC4-9B4D-0DB45B8261F0/VS2012.5.exe)        |
| 2015                  | [Download visual Studio 2015 community](http://download.microsoft.com/download/0/B/C/0BC321A4-013F-479C-84E6-4A2F90B11269/vs_community.exe)        |
| 2017                  | [Download visual Studio 2017 community](https://download.visualstudio.microsoft.com/download/pr/4035d2dd-2d45-48eb-9104-d4dc7d808a7b/f5675416a31cbf8c29e74d75a1790cf7/vs_community.exe)        |
| 2019                  | [Download visual Studio 2019 community](https://download.visualstudio.microsoft.com/download/pr/8e9dbf43-d1e3-495c-b03d-7178db3fc365/5c1dca106a963f60dc71a1a6e0cd2735/vs_community.exe)        |
| 2022                  | [Download visual Studio 2022 community](https://c2rsetup.officeapps.live.com/c2r/downloadVS.aspx?sku=community&channel=Release&version=VS2022&source=VSLandingPage&includeRecommended=true&cid=2030:3f344ea787f146a2b11f95b4f0a40155/vs_community.exe)        |


Source: https://quasar.ugent.be/files/doc/cuda-msvc-compatibility.html