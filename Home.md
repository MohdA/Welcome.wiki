rsuurun@lonrs10425: /apps/IRDuatapps/rsu/ignite-platform-deployment-47.3.9> cat deploy.yaml
---
  - include: copy.yaml

  - include: install.yaml error_file_suffix="deploy" execution_phases=['Installed','Stopped','Activated','Started']

  - include: stop.yaml error_file_suffix="deploy" execution_phases=['Installed','Stopped','Activated','Started']

  - include: activate.yaml error_file_suffix="deploy" execution_phases=['Installed','Stopped','Activated','Started']

  - include: start.yaml error_file_suffix="deploy" execution_phases=['Installed','Stopped','Activated','Started']
#Copy.yaml
---
- hosts: platform-server
  gather_facts: False

  vars_files:
    - components/version.yaml
    - [ "components/platform_core_{{ site }}.yaml", components/platform_core.yaml ]

  pre_tasks :

     - include : components/selected.yaml


  tasks :

    - include_role:
        name: legacy
        tasks_from: copy.yaml
      with_items:
          - "{{ component_list|selectattr('type', 'equalto', 'legacy')|list }}"
      loop_control:
        loop_var: component
      when : envName != "prod" and envName != "prl"

    - include_role:
        name: legacy
        tasks_from: copy_prod.yaml
      with_items:
          - "{{ component_list|selectattr('type', 'equalto', 'legacy')|list }}"
      loop_control:
        loop_var: component
      when : envName == "prod" or envName == "prl"

    - include_role:
        name: foundation
        tasks_from : copy.yaml
      with_items:
          - "{{ component_list|selectattr('type', 'equalto', 'foundation')|list }}"
      loop_control:
        loop_var: component
      when : envName != "prod" and envName != "prl"

    - include_role:
        name: foundation
        tasks_from : copy_prod.yaml
      with_items:
          - "{{ component_list|selectattr('type', 'equalto', 'foundation')|list }}"
      loop_control:
        loop_var: component
      when : envName == "prod" or envName == "prl"

  post_tasks :
     - name: Finish Changes
       wait_for: timeout=20
       delegate_to: localhost
------------------------------------------------------------
#install.yaml
---
- hosts: platform-server
  gather_facts: False

  vars:
    srcLocation : "{{ location }}"
    envRoot : "{{ env_root }}"
    state : Installed
    dump_file_suffix : "{{ error_file_suffix | default(state) }}"
    phases : "{{ execution_phases | default([state]) }}"
    checkParameters : "{{ validate_all_component_versions_before_deployment | default(false) }}"

  vars_files:
    - components/version.yaml
    - [ "components/platform_core_{{ site }}.yaml", components/platform_core.yaml ]

  pre_tasks :

     - include : components/load_failed_components.yaml

     - include : components/selected.yaml

     - include : components/determine_versions.yaml   component_location="{{ srcLocation }}"   check_parameters="{{ checkParameters }}"

  tasks :

    - name : "Install Phase"
      block:
      - include_role:
          name: legacy
          tasks_from: propagate.yaml
        with_items:
            - "{{ component_list|selectattr('name', 'equalto', 'cache')|list }}"
        loop_control:
          loop_var: component

      - include_role:
          name: legacy
        with_items:
            - "{{ component_list|rejectattr('name', 'equalto', 'cache')|selectattr('type', 'equalto', 'legacy')|list }}"
        loop_control:
          loop_var: component

      - include_role:
          name: foundation
        with_items:
            - "{{ component_list|selectattr('type', 'equalto', 'foundation')|list  }}"
        loop_control:
          loop_var: component

      rescue:
        - include : components/save_failed_components.yaml

  post_tasks :
     - name: Finish Changes
       wait_for: timeout=60
       delegate_to: localhost
-----------------------

#stop.yaml

---
- hosts: platform-server
  gather_facts: False

  vars :
    state: Stopped
    envRoot : "{{ env_root }}"
    dump_file_suffix : "{{ error_file_suffix | default(state) }}"
    phases : "{{ execution_phases | default([state]) }}"
    excluded_list : ["cache-utils-services","cachereconmgr"]

  vars_files:
    - components/version.yaml
    - [ "components/platform_core_{{ site }}.yaml", components/platform_core.yaml ]

  pre_tasks :
     - include : components/load_failed_components.yaml

     - include : components/selected.yaml

  tasks :

    - name : "Stop Phase"
      block:
      - include : components/stop.yaml
        when : component.name not in excluded_list
        with_items:
            - "{{ component_list|reverse|list }}"
        loop_control:
          loop_var: component

      rescue:
        - include : components/save_failed_components.yaml
---------------------------------------

activate.yaml


---
- hosts: platform-server
  gather_facts: False

  vars :
    srcLocation : "{{ location }}"
    envRoot : "{{ env_root }}"
    state: Activated
    dump_file_suffix : "{{ error_file_suffix | default(state) }}"
    phases : "{{ execution_phases | default([state]) }}"
    checkParameters : "{{ validate_all_component_versions_before_deployment | default(false) }}"

  vars_files:
    - components/version.yaml
    - [ "components/platform_core_{{ site }}.yaml", components/platform_core.yaml ]

  pre_tasks :
     - include : components/load_failed_components.yaml

     - include : components/selected.yaml

     - include : components/determine_versions.yaml   component_location="{{ srcLocation }}"   check_parameters="{{ checkParameters }}"

  tasks :

    - name : "Activate Phase"
      block:
      - include_role:
           name: legacy
           tasks_from: activate.yaml
        with_items:
            - "{{ component_list|selectattr('type', 'equalto', 'legacy')|list }}"
        loop_control:
          loop_var: component

      - include_role:
           name: foundation
           tasks_from: activate.yaml
        with_items:
            - "{{ component_list|selectattr('type', 'equalto', 'foundation')|list }}"
        loop_control:
          loop_var: component

      rescue:
        - include : components/save_failed_components.yaml

  post_tasks :
     - name: Finish Changes
       wait_for: timeout=60
       delegate_to: localhost
---------------------------------------------------------------

#start.yaml
---
- hosts: platform-server
  gather_facts: False

  vars :
    state: Started
    envRoot : "{{ env_root }}"
    dump_file_suffix : "{{ error_file_suffix | default(state) }}"
    phases : "{{ execution_phases | default([state]) }}"
    excluded_list : ["cache-utils-services","cachereconmgr", "global-cachemgr"]
    check_params_before_start : "{{ validate_each_component_before_start_phase | default(false) }}"

  vars_files:
    - components/version.yaml
    - [ "components/platform_core_{{ site }}.yaml", components/platform_core.yaml ]

  pre_tasks :
     - include : components/load_failed_components.yaml

     - include : components/selected.yaml

  tasks :

    - name : "Start Phase"
      block:
        - set_fact:
            excluded_list : "{{ excluded_list + ['cachemgr'] }}"
          when : item.name == 'cache'
          with_items:
              - "{{ component_list}}"

        - include : components/start.yaml
          when : component.name not in excluded_list
          with_items:
              - "{{ component_list|list }}"
          loop_control:
            loop_var: component

      rescue:
        - include : components/save_failed_components.yaml
