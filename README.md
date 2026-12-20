# VPLS-MAC-VRF
Rodando  EVPN com VPLS tradicional e instâncias MAC-VRF




![alt text](https://github.com/Alessandrobsdx/VPLS-MAC-VRF-/blob/main/topologia.png)



Através dos PES (eVOS) e (eVOS3) faremos comunicação entre o CE116 e CE17, pela vlan 600 nas portas do switch ao invés de access será modo trunk.

Vamos verificar as configurações dos PES.

(eVOS).

![alt text](https://github.com/Alessandrobsdx/VPLS-MAC-VRF-/blob/main/evos-conf.png)


(eVOS3).

![alt text](https://github.com/Alessandrobsdx/VPLS-MAC-VRF-/blob/main/evos3-conf.png)


Configurações dos SWITCHS METROS.

SW-METRO-02

![alt text](https://github.com/Alessandrobsdx/VPLS-MAC-VRF-/blob/main/sw-metro2.png)


SW-METRO-03

![alt text](https://github.com/Alessandrobsdx/VPLS-MAC-VRF-/blob/main/sw-metro3.png)



Se tudo esta certo vamos verificar o bgp dos PES.


(eVOS).

![alt text](https://github.com/Alessandrobsdx/VPLS-MAC-VRF-/blob/main/bgp-evos.png)




(eVOS3).

![alt text](https://github.com/Alessandrobsdx/VPLS-MAC-VRF-/blob/main/bgp-evos3.png)



Agora a parte do tunnel vppls nos PES.

(eVOS).

![alt text](https://github.com/Alessandrobsdx/VPLS-MAC-VRF-/blob/main/evos-vpls.png)



(eVOS3).

![alt text](https://github.com/Alessandrobsdx/VPLS-MAC-VRF-/blob/main/evos3-vpls.png)


Teste entres os CES.

CE16

![alt text](https://github.com/Alessandrobsdx/VPLS-MAC-VRF-/blob/main/CE16.png)


CE17

![alt text](https://github.com/Alessandrobsdx/VPLS-MAC-VRF-/blob/main/CE17.png)
