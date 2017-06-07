- 在gemfile中引入本地gem,通过指定path来指定本地gem,path的目录到gem的根目录
- 在development.rb中进行设置保证可以动态载入本地gem修改
~~~~
 RELOAD_GEM = lambda do |gem|
  # $"会输出所有载入内存的ruby文件地址
  $".grep(Regexp.new(gem)).each do |file|
    # 从新载入和gem相关的所有ruby文件
    load file
  end
end

  # rails正常情况下会监听autoload路径下文件的改动然后重新加载,该设置就是让每次请求过来rails都重新加载所有文件
  config.reload_classes_only_on_change = false
  # 调用rails的钩子方法 该方法在autoload_path路径下的文件改变时会被触发
  config.to_prepare do
    RELOAD_GEM.call 'gem_in_action'
  end
~~~~

- 修改本地gem代码
- 到网页看输出结果是否改变