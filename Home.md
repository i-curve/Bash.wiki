Welcome to the Bash wiki!

## 常用脚本

1. [ubuntu一件配置](https://github.com/i-curve/Bash/wiki/ubuntu18%E4%B8%80%E4%BB%B6%E9%85%8D%E7%BD%AE%E8%84%9A%E6%9C%AC)
2. [虚拟内存管理脚本](https://github.com/i-curve/Bash/wiki/%E8%99%9A%E6%8B%9F%E5%86%85%E5%AD%98%E7%AE%A1%E7%90%86)
3. [lnmp一件安装脚本](https://github.com/i-curve/Bash/wiki/lnmp%E4%B8%80%E4%BB%B6%E5%AE%89%E8%A3%85%E8%84%9A%E6%9C%AC)
4. [trojan一件安装脚本](https://github.com/i-curve/Bash/wiki/Trojan%E5%AE%89%E8%A3%85%E8%84%9A%E6%9C%AC)
5. [DNS安装脚本](https://github.com/i-curve/Bash/wiki/DNS-%E6%9C%8D%E5%8A%A1%E5%99%A8%E5%AE%89%E8%A3%85%E8%84%9A%E6%9C%AC)
## 疑难解答

安装wordpress的web服务器过了一段时间后发现只有文字,图片等一些列的css文件无法加载
如图:
![error](https://github.com/i-curve/Bash/blob/master/img/error.png)  
问题的原因是wordpress的数据库的wp_option中有两个值siteurl和home的值,这刚开始的时候是空的,
这也就意味着所有的访问等可以正常访问的所需要的文件。但是随着登陆次数的增多，wordpress会自动
填充一个值，当填充的和正常的文件不在一个位置是就出现了上述情况。

尤其是针对一个主机，搭建多个服务器，同过不同的域名进行导向，很容易出现这个问题。

- 解决方法：
1. 进入mysql，并选择相应的数据库
2. desc wp_options;
![desc](https://github.com/i-curve/Bash/raw/master/img/desc.png)  
3. select option_name,option_value from wp_options where option_name='siteurl' or option_name='home';  
其中，siteurl和home是表中option_name的值，由于表太多，因此要加上条件显示option_value的值
4. 样例，在option_value中填入自己对应的值，重启nginx或者apache2即可
update wp_options set option_value='' where option_name='siteurl' or option_name='home';
