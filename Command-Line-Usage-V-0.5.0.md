

## Overview

This is the function tool set for the Oracle public cloud. This tool will allow you to have command line functions provisioning and maintaining cloud elements in the Oracle public cloud.

    * The gem handles Baremetal, IaaS and PaaS(JaaS, DBaaS, SOA) functionality
    * Version 0.5.0

Note: This page is the same as the file in the Gem

## General
The base command for all functions is opc, followed by the service you want to leverage. For the IaaS services(compute, network, blockstorage) there is a concept of administration/configuration containers where configuration objects or stored. Containers always start with a "/" the base container for all of your objects is "/Compute-your id domain/"  you need to specify the entire container tree, this will be spelled out in the documentation Also for all of these methods the REST endpoint will be different for each account so it needs to be passed via the -R flag

    * example:  opc compute instance -A list -C <Container_name>

# Full list of Commands

       opc compute instance (options)           opc network secrule (options)     
       opc paas jcs (options)                   opc network secapp (options) 
       opc paas dbcs (options)                  opc network seclist (options)
       opc paas soa (options)                   opc network secassoc (options)
       opc paas datagrid (options)              opc network ssh_key (options)
       opc blockstorage (options)               opc network seciplist (options)
       opc orchestration (options)              opc network ip_reservation (options)
       opc bmc instance (options)               opc network ip_association (options)
       opc bmc network vcn (options)            opc bmc network subnets (options)
       opc bmc ecosystem (options)              opc bmc network gateway (options)  
       opc bmc network route (options)          opc bmc storage (options)

## Java Cloud Service


    * jcsmanage -I instance name -S jcs soa -A stop, start, scaleup, scalein, avail_patches, applied_patches,
      patch_precheck, patch, patch_rollback
       * patch_precheck, patch, and patch_rollback: requires --patch_id
       * scalein : requires --server_id

## Database Cloud Service

    * dbcsmanage -I instance name -A stop, start, scaleup, scalein, avail_patches,
       applied_patches, patch_precheck, patch, patch_rollback
        patch_precheck, patch, and patch_rollback: requires --patch_id
        scalein : requires --server_id





