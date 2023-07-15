```
function export_java_env {
  java_environments=""
  echo_log "## Exporting Java Environment Variables ##"

  while IFS='=' read -r name value ; do
    if [[ $name == *'JAVA_'* ]] && [[ $name != "JAVA_HOME" ]] && [[ $name != "JAVA_VERSION" ]]; then
     java_environments="$java_environments  ${!name} ";
    fi
  done < <(env)
  export SPRINGBOOT_OPTS="$java_environments"

}

export_java_env
java $SPRINGBOOT_OPTS -jar $jar_file_name
```