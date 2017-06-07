- 在项目目录下进入irb
- $: 命令输出所有载入的库的地址
~~~~
  # 将当前gem的lib地址加载进入内存
  $: << File.expand_path("./lib")
~~~~

- require 'gem_in_action' 
- 使用gem中的类和方法
~~~~
  GemInAction::Hello.hello #hello
~~~~
- 定义reload的方法可以重新载入gem
~~~~
  def reload gem
    # $" 会输出所有跟gem相关的载入的ruby文件地址
    $".grep(Regexp.new(gem)).each do |file|
      load file   
    end
  end
~~~~

- 修改gem中的代码
- reload gem
- 查看结果