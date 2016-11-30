3D Text will always overlay all other game objects unless you apply a custom 3D Text Shader. 

Create a .shader file in a text editor with the following code:

     Shader "GUI/3D Text Shader" { 
         Properties {
              _MainTex ("Font Texture", 2D) = "white" {}
              _Color ("Text Color", Color) = (1,1,1,1)
         }
  
         SubShader {
             Tags { "Queue"="Transparent" "IgnoreProjector"="True" "RenderType"="Transparent" }
             Lighting Off Cull Off ZWrite Off Fog { Mode Off }
             Blend SrcAlpha OneMinusSrcAlpha
             Pass {
                 Color [_Color]
                 SetTexture [_MainTex] {
                     combine primary, texture * primary
                 }
             }
         }
     }

Save the file in the Assets folder of your project. 

2. In the Unity Editor, create a Material. Apply the Shader to the Material. 

3. Locate the font you are using. Change the “Character” field from “Dynamic” to “Unicode.” Create an editable copy.

4. Apply the copy of the font to the Shader Material. 

5. Apply the Shader Material to the 3d Text.

6. In the 3D Text Mesh Renderer component under “Materials,” change the “Element 0” field to the Shader Material. In the Text Mesh component, make sure the font is the same as the font in the Shader Material. 

7. Position your game objects. 