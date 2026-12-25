<br />
<p align="center">
    <img src="images/logo_cefet.png" alt="Logo" width="256" height="188">
  </a>

  <h3 align="center">CELSO SUCKOW DA FONSECA FEDERAL CENTER FOR TECHNOLOGICAL EDUCATION (CEFET/RJ)</h3>

  <p align="center">
   SECOND REPORT FOR THE SYSTEMS AUTOMATION COURSE
    <p align="right">
     Students: Caio Lima and Erick Silva  
    <p align="right">
     Professor: Betania Gomes da Silva Filha
  </p>
</p>

<!-- TABLE OF CONTENTS -->
<details open="open">
  <summary>Table of Contents</summary>
  <ol>
       <li><a href="#introduction">Introduction</a>
       <li><a href="#project-proposal">Project Proposal</a>
         <ul>
          <li><a href="#chosen-plc-and-hmi">Chosen PLC and HMI</a></li>
          <li><a href="#communication-protocol">Communication Protocol</a></li>
          <li><a href="#hmi-tutorial">HMI Tutorial</a></li>
         </ul>
      </li>
       <li><a href="#methodology">Methodology</a>
      <ul>
        <li><a href="#software-used">Software Used</a></li>
        <li><a href="#code-and-tag-list">Code and Tag List</a></li>
        <li><a href="#integration-challenges">Integration Challenges</a></li>
      </ul>
    </li>
    <li><a href="#conclusion">Conclusion</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#references">References</a></li>
  </ol>
</details>




# Introduction
<p align="justify">&ensp;&ensp;&ensp;&ensp;Systems automation solutions tend, in general, to be straightforward in concept but complex in execution. This is because unforeseen events outside the project's scope, which may end up affecting how the implementation works, are usually hard to anticipate, for beginner and experienced programmers alike, and this can cause problems later on. For that reason, tools that allow a more accurate and realistic simulation of these solutions are extremely relevant for learning the technologies used in industry, an environment where mistakes can cause large financial losses. The proposal described here consists of a process automation algorithm written in LADDER, a supervisory system showing the industrial plant and its processes and, finally, the integration of both with the Factory I/O software, which allowed all of these components to be validated in practice.
</p>
<p align="justify">&ensp;&ensp;&ensp;&ensp;This work used Master Tool IEC XE, version 3.30, a software package for building a program in PLC languages, LADDER in this case, and simulating it in a few simple situations. The XE edition was chosen because it can communicate, over the OPC protocol, with Factory I/O, a 3D simulation tool for industrial environments introduced in the course. In addition, the XE edition proved to have more robust tools for building the supervisory system.
</p>
<p align="justify">&ensp;&ensp;&ensp;&ensp;The environment proposed for this project's problem scenario was the following:
</p>

[![Factory I/O scene proposed for the project][cena-screenshot]](https://www.youtube.com/watch?v=tYJcJnaB8Tg&feature=youtu.be)

<p align="justify">&ensp;&ensp;&ensp;&ensp;Taking into account every factor present in the environment, the project was developed to provide a complete solution to the scenario presented, which is based on one of Factory I/O's default scenes. The scene has a production line with two CNC machines that produce complementary parts: lids and bases. Part transport must be controlled according to the following criteria: the conveyors should only run when parts are passing over them; the input conveyors must not carry new parts while there are parts waiting to be picked up by the robotic arms; and there is no need to worry about transport conflicts, because the machining times are different.
 </p>
 
# Project proposal
&ensp;&ensp;&ensp;&ensp;To frame the project, we were given a list of inputs and actuators, which were taken into account when building the solution. Some of them were renamed in the program, in most cases to make the names consistent. The full program is available in the [Código](https://github.com/Erickrk/auto-industrial/tree/main/Código) (code) folder of this repository and as a PDF at this [link](code.pdf). The one exception is the "Archive.prj" file, which is too large for GitHub and is available [here](https://drive.google.com/drive/folders/1T5UyivfZ1hsSZ5lfcdE6__ubLG7W6EIX?usp=sharing). The image below maps the variables we were given to the ones in the Factory I/O scene and the ones used in the code:

<p align="center">
    <img src="images/tags_factory.png"
  </a>
</p>
<p align="justify">&ensp;&ensp;&ensp;&ensp;The four flowcharts below describe the same code, but we chose to split them up to make the processes easier to follow. Each flowchart starts from one of the four interactive inputs required for the project, that is, the four buttons that control the system as a whole: "start", "stop", "emergency" and "reset".
    
</p>

<p align="center">
    <img src="images/projeto%20final%20automação.png" width="500"
  </a>
<p align="center">
    <img src="images/projeto%20final%20automação%20(1).png" width="500"
  </a>
<p align="center">
    <img src="images/projeto%20final%20automação%20(2).png" width="500"
  </a>
<p align="center">
    <img src="images/projeto%20final%20automação%20(3).png"
  </a>

<p align="justify">&ensp;&ensp;&ensp;&ensp;After carrying out the integration, implementing the code and designing the supervisory screen, we obtained the following result:
<p align="center">
    <img src="images/sol_1.png"
  </a>
    
## HMI Tutorial

 <p align="center">
   <img src="images/ihm.png" width="650"
  </a>

<p align="justify">&nbsp;&nbsp;&nbsp;&nbsp;To explain the features of the supervisory system we built, we divided it into 5 parts:</p>

<p align="justify">
   
   1. This section holds the system's operating buttons: "start", "stop", "reset" and "emergency". A single click activates each one. 
   
   2. This area shows the CNC part counts, where "base" is the count for CNC 1 and "tampa" (lid) is the count for CNC 2.
    
   3. This part holds the lights that show the system's operating state, as well as the count alarm.
   
   4. This section shows the system's plant layout. Here we can see the state of every conveyor and of the CNCs: they are gray when inactive and green when active.
   
   5. The box symbols are used to simulate objects passing the sensors, and each click represents a change of state. So the first click simulates an object arriving at the sensor and the second simulates it leaving.
  </p> 
 
## Chosen PLC and HMI
&nbsp;&nbsp;&nbsp;&nbsp;The PLC chosen was Altus's XP340. We picked it for the project because it is the same controller used in [[1]](https://www.altus.com.br/base-conhecimento/categoria/19/detalhe/538/-5Bvideo-5D-nexto---integracao-com-software-factoryio-via-opc-da), the video showing how to integrate Factory I/O with Master Tool. This device is a fairly recent Altus release, announced as a Nexto Xpress PLC with WebServer support. Among its features, it also stands out for allowing supervision and monitoring screens to be built without a SCADA system.
</p>

<p align="center">
    <img src="images/xp340.jpg"
   </a>
    
&nbsp;&nbsp;&nbsp;&nbsp;To recap the characteristics covered in the previous reports, according to [[2]](https://www.altus.com.br/post/294/conheca-o-xp340-2c-clp-nexto-xpress-com-suporte-a-webserver) the PLC "has 16 digital inputs, 16 transistor digital outputs, 5 V/I analog inputs, 2 RTD (3-wire) analog inputs and 4 analog outputs. Designed to meet the requirements of highly connected environments, the solution features RS-485 serial, CAN and USB communication interfaces, as well as support for a wide range of communication protocols, such as MODBUS TCP Client/Server, OPC DA and OPC UA." The source also describes features for interacting with the cloud, which makes this PLC a powerful tool for IoT.
</p>

<p align="justify">&nbsp;&nbsp;&nbsp;&nbsp;The HMI (Human-Machine Interface) is an important tool in industry. It acts as an intermediary between the operator and the machinery, usually works together with a PLC, and has many possible applications. A common one is using the HMI to collect data coming from the PLC and present it visually, which makes it easier to read important information about the processes being monitored. 
</p>
    
 <p align="center">
    <img src="images/ihmx2.png"
  </a>

<p align="justify">&nbsp;&nbsp;&nbsp;&nbsp;When choosing a suitable HMI for the project, we first considered the PLC model selected earlier, since the two must be compatible. In addition, the supervisory screen we designed is simple and practical to use and fairly small, which led us to choose a medium screen size. For these reasons the device chosen was the X2 base 7, a model from Altus's X2 series, a product line built on an OPC UA architecture. Its 7-inch touchscreen also makes it easier to operate and read. It also has an Ethernet interface and RS-232, RS-422/485 and USB serial communication interfaces.
    </p>
    
 <p align="center">
   <img src="images/ihm_cod.png"
  </a>

## Communication Protocol
&nbsp;&nbsp;&nbsp;&nbsp;MODBUS/TCP was chosen for communication between the HMI and the PLC. This protocol is very well established in the market and follows the client-server model [[3]](https://www.youtube.com/watch?v=7EhaynO6B8I&feature=youtu.be). It is also simple to configure and easy to convert to other standards. 
    
&ensp;&ensp;&ensp;&ensp;MODBUS was originally developed for the RS-232/485 standards, but in our solution we intend to use Ethernet, since both devices support it, according to their respective manual and catalog, available at [[4]](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&ved=2ahUKEwj7q66l7tHwAhVErJUCHVO9BxIQFjABegQIAxAD&url=https%3A%2F%2Fwww.altus.com.br%2Fsuporte%2Fdownload%2Fbaixararquivo%2FAwMLVQ%3D%3D%2F2&usg=AOvVaw1clxJuwROPzcRbBm9jxN2P) and [[5]](https://www.altus.com.br/suporte/download/baixararquivo/AwIEXw==/2).
    
    
# Methodology

&nbsp;&nbsp;&nbsp;&nbsp;To build the code, we used two main references: [[6]](https://www.youtube.com/watch?v=tYJcJnaB8Tg&feature=youtu.be), a video of the Factory I/O scene running, and [[7]](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwi63YXyqvvvAhUdGbkGHWnsD88QFjABegQIBRAD&url=https%3A%2F%2Fwww.altus.com.br%2Fsuporte%2Fdownload%2Fbaixararquivo%2FAwEBXQ%3D%3D%2F2&usg=AOvVaw0EL58cT6buirM9HBKLUfaF), the Master Tool IEC XE MT8500 user manual, which contains very relevant information, such as how counters and edge-triggered interrupts work. The supervisory system was based on the lecture given on the subject.
</p>

## Software Used

* [Whimsical](https://whimsical.com)
<p align="justify">&nbsp;&nbsp;&nbsp;&nbsp;This website brings together a range of collaborative tools. In this project we used it to create the flowcharts shown above. </p>

* [MasterTool IEC XE](https://www.altus.com.br/produto/9/clp-nexto#mastertool)
<p align="justify">&nbsp;&nbsp;&nbsp;&nbsp;This was the main software used in this project. It is a complete programming environment developed by Altus and made available for free on its platforms. We used it to write all of the code for the problem, in the visual LADDER language, and to build the project's supervisory system. </p>

* [Factory I/O](https://factoryio.com/)
<p align="justify">&nbsp;&nbsp;&nbsp;&nbsp;Factory I/O is a 3D simulation software for studying automation technologies, most commonly PLCs. The problem scenario was generated from one of its built-in scenes, which are inspired by the most common industrial applications. It can also be integrated with MasterTool IEC XE, which allows a more realistic simulation of the code and supervisory system. </p>

## Code and Tag List
<p align="justify">&nbsp;&nbsp;&nbsp;&nbsp;Pulse timers were used so that conveyors 2 and 3 keep running beyond the edge pulse triggered when a part passes the sensor. Rising and falling edges were also used to capture parts arriving at and leaving the sensors, and up counters were used to meet the requirement of sounding an alarm when either line reaches a production of twenty parts.

&ensp;&ensp;&ensp;&ensp;As mentioned above, the code and the tag list are available in the [Código](https://github.com/Erickrk/auto-industrial/tree/main/Código) (code) folder of this repository and as a PDF at this [link](code.pdf), and the "Archive.prj" file is available outside GitHub, [here](https://drive.google.com/drive/folders/1T5UyivfZ1hsSZ5lfcdE6__ubLG7W6EIX?usp=sharing).

## Integration Challenges
</p>
<p align="justify">&nbsp;&nbsp;&nbsp;&nbsp;The integration between Factory I/O and Master Tool was completed successfully. Along the way, we found some differences from the code presented earlier in the course and, as a result, from comments made in class. One of them concerns the sensors, which had to be treated as normally open even though they are light-beam sensors, because they behaved inconsistently when treated as normally closed.

<p align="justify">&nbsp;&nbsp;&nbsp;&nbsp;We also noticed a difference from the scenario as first presented: the machining times of CNC 1 and CNC 2 were the same, so we had to add timers to avoid conflicts and parts piling up on the output conveyor. Some finer adjustments could also be made if the CNC control were programmed too, but that was not required for this project. Because some of the CNC variables were not controlled by our program, the Factory I/O simulation sometimes behaved erratically.

# Conclusion

<p align="justify">&nbsp;&nbsp;&nbsp;&nbsp;Both software packages used in this project proved to be excellent learning tools, allowing us to gain a lot of hands-on knowledge without a physical lab. Designing the code and choosing the PLC and HMI are very common tasks in an automation engineer's daily work, and the proposed challenge gave us a broad understanding of the subject. Integrating with a realistic system was also a source of many interesting ideas, showing how the signals we handle in code really interact, which is not always easy to see with simpler simulation tools.
    
<!-- CONTACT -->
# Contact

Caio Lima - [LinkedIn](https://www.linkedin.com/in/caiolimapeixoto/) - [Email](caiopeixoto16@gmail.com)


Erick Silva - [LinkedIn](https://www.linkedin.com/in/silva-erick/) - [Email](ericksilvarod@gmail.com)


# References

* [Video on integrating Factory I/O with Master Tool](https://www.altus.com.br/base-conhecimento/categoria/19/detalhe/538/-5Bvideo-5D-nexto---integracao-com-software-factoryio-via-opc-da)
* [XP340 product announcement](https://www.altus.com.br/post/294/conheca-o-xp340-2c-clp-nexto-xpress-com-suporte-a-webserver)
* [Video on industrial Ethernet and some relevant protocols](https://www.youtube.com/watch?v=7EhaynO6B8I&feature=youtu.be)
* [The project's scene running](https://www.youtube.com/watch?v=tYJcJnaB8Tg&feature=youtu.be)
* [Nexto Xpress manual](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&ved=2ahUKEwj7q66l7tHwAhVErJUCHVO9BxIQFjABegQIAxAD&url=https%3A%2F%2Fwww.altus.com.br%2Fsuporte%2Fdownload%2Fbaixararquivo%2FAwMLVQ%3D%3D%2F2&usg=AOvVaw1clxJuwROPzcRbBm9jxN2P)
* [HMI catalog](https://www.altus.com.br/suporte/download/baixararquivo/AwIEXw==/2)
* [Master Tool user manual](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwi63YXyqvvvAhUdGbkGHWnsD88QFjABegQIBRAD&url=https%3A%2F%2Fwww.altus.com.br%2Fsuporte%2Fdownload%2Fbaixararquivo%2FAwEBXQ%3D%3D%2F2&usg=AOvVaw0EL58cT6buirM9HBKLUfaF)




<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[cena-screenshot]: images/sol_3.png
[fluxo0]: images/projeto%20final%20automação.png
