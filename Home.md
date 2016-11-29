#안전 채팅프로그램
>**I.L.P Team**  
>Open Source Team Project  
>이경화, 전종찬, 서재혁, 최재현  
>발표자 : 이경화      


##1. 선정된 오픈소스
> - <https://github.com/FluffyCatFoot/chat-server>  
> - <https://github.com/FluffyCatFoot/chat-client>  


>에서 팀원 중 한명인 종찬이가 자신의 GitHub저장소로 fork한다.  
>종찬이를 제외한 나머지 팀원은 종찬이가 fork한 저장소를 나의 GitHub저장소로 복사하기 위해 fork버튼을 누른다.  
  
![이미지](https://github.com/shin930829/image/blob/master/img/0.GIF)
>그러면 종찬이의 chat-server와 chat-client저장소로부터 나의 GitHub저장소로 fork된다.
> - <https://github.com/shin930829/chat-server>  
> - <https://github.com/shin930829/chat-client>  

![이미지](https://github.com/shin930829/image/blob/master/img/15.GIF)

##2. server 채팅 프로그램
>로컬 저장소를 만들 디렉터리에 clone을 하여 명시된 리모트 저장소의 데이터를 모두 받아온다.  
>이 때, 디렉터리명을 명시하지 않아 리모트 저장소의 디렉터리명과 동일하게 만들어진다.  
>생성된 디렉터리에 fork된 파일들이 있는 것을 확인한다.  
>chat-server2브랜치를 새로 만들고 HEAD를 이동시킨다.  

![이미지](https://github.com/shin930829/image/blob/master/img/16.GIF)  

![이미지](https://github.com/shin930829/image/blob/master/img/16-2.gif)  
>로컬 저장소에 수정한 Server.java파일을 복사한다.    

![이미지](https://github.com/shin930829/image/blob/master/img/17-2.gif)  
>git이 추적하게 하거나 커밋을 위한 준비상태로 만들기 위해 state에 추가한다.    
>Add로 추가된 Server.java파일을 커밋메시지 "Added comment entirely"와 함께 커밋한다.    
>log명령어로 커밋 히스토리를 확인한다.    

![이미지](https://github.com/shin930829/image/blob/master/img/17.GIF)  
>로컬의 커밋된 데이터를 리모트 저장소에 업로드가 되도록 push한다.    
>GitHub의 username을 적고 대화상자에 패스워드를 입력한다.   
 
![이미지](https://github.com/shin930829/image/blob/master/img/18.GIF)  
><https://github.com/shin930829/chat-server>에 chat-server2 브랜치가 push되었다.    

![이미지](https://github.com/shin930829/image/blob/master/img/19.GIF)  
>push된 chat-server2브랜치를 Pull request하기 위해 New pull request버튼을 누른다.  

![이미지](https://github.com/shin930829/image/blob/master/img/20.GIF)  
>Pull request을 위해 코멘트를 간단하게 작성한 후 Create pull request버튼을 클릭한다.   

![이미지](https://github.com/shin930829/image/blob/master/img/21.GIF)  
>종찬이의 chat-server저장소에 코멘트와 함께 pull request 되었다.  

![이미지](https://github.com/shin930829/image/blob/master/img/22.GIF)  
>그럼 종찬이는 pull request된 것을 받아들여 Merge한다.  

![이미지](https://github.com/shin930829/image/blob/master/img/23.GIF) 
##3. client 채팅 프로그램
>로컬 저장소를 만들 디렉터리에 clone을 하여 명시된 리모트 저장소의 데이터를 모두 받아온다.  
>이 때, 디렉터리명을 명시하지 않아 리모트 저장소의 디렉터리명과 동일하게 만들어진다.  
>생성된 디렉터리에 fork된 파일들이 있는 것을 확인한다.  
>chat-client2브랜치를 새로 만들고 HEAD를 이동시킨다.  

![이미지](https://github.com/shin930829/image/blob/master/img/1.GIF)  

![이미지](https://github.com/shin930829/image/blob/master/img/1-2.gif)  
>로컬 저장소에 수정한 Client.java파일을 복사한다.    

![이미지](https://github.com/shin930829/image/blob/master/img/2-2.gif)  
>**첫번째 커밋**  
>git이 추적하게 하거나 커밋을 위한 준비상태로 만들기 위해 state에 추가한다.    
>Add로 추가된 Server.java파일을 커밋메시지 "Added comment entirely"와 함께 커밋한다.  

![이미지](https://github.com/shin930829/image/blob/master/img/2.GIF)  
>**두번째 커밋**  
>git이 추적하게 하거나 커밋을 위한 준비상태로 만들기 위해 state에 추가한다.    
>Add로 추가된 Server.java파일을 커밋메시지 "Save and open contents for the chat"와 함께 커밋한다.  

![이미지](https://github.com/shin930829/image/blob/master/img/3.GIF)  
>**세번째 커밋**  
>git이 추적하게 하거나 커밋을 위한 준비상태로 만들기 위해 state에 추가한다.    
>Add로 추가된 Server.java파일을 커밋메시지 "Added time-info"와 함께 커밋한다.  

![이미지](https://github.com/shin930829/image/blob/master/img/4.GIF)  
>**네번째 커밋**  
>git이 추적하게 하거나 커밋을 위한 준비상태로 만들기 위해 state에 추가한다.    
>Add로 추가된 Server.java파일을 커밋메시지 "Open a pic to the chat-room"와 함께 커밋한다.  

![이미지](https://github.com/shin930829/image/blob/master/img/5.GIF)  
>**다섯번째 커밋**  
>git이 추적하게 하거나 커밋을 위한 준비상태로 만들기 위해 state에 추가한다.    
>Add로 추가된 Server.java파일을 커밋메시지 "Added a func showing count of list index"와 함께 커밋한다.  

![이미지](https://github.com/shin930829/image/blob/master/img/6.GIF)  
>**여섯번째 커밋**  
>git이 추적하게 하거나 커밋을 위한 준비상태로 만들기 위해 state에 추가한다.    
>Add로 추가된 Server.java파일을 커밋메시지 "Expanded a func of menu-bar"와 함께 커밋한다.  

![이미지](https://github.com/shin930829/image/blob/master/6-2.GIF)  
>**마지막번째 커밋**  
>git이 추적하게 하거나 커밋을 위한 준비상태로 만들기 위해 state에 추가한다.    
>Add로 추가된 Server.java파일을 커밋메시지 "Save a pic to the chat-room"와 함께 커밋한다.  

![이미지](https://github.com/shin930829/image/blob/master/img/7.GIF)  
>log명령어와 함께 사용된--oneline옵션은 각 커밋들의 메세지와 체크섬만 한 줄씩 출력된다.  

![이미지](https://github.com/shin930829/image/blob/master/img/8.GIF)
>로컬의 커밋된 데이터를 리모트 저장소에 업로드가 되도록 push한다.    
>GitHub의 username을 적고 대화상자에 패스워드를 입력한다.   
 
![이미지](https://github.com/shin930829/image/blob/master/img/9.GIF)  
><https://github.com/shin930829/chat-client>에 chat-client2 브랜치가 push되었다.    

![이미지](https://github.com/shin930829/image/blob/master/img/11.GIF)  
>push된 chat-client2브랜치를 Pull request하기 위해 New pull request버튼을 누른다.  

![이미지](https://github.com/shin930829/image/blob/master/img/12.GIF)  
>Pull request을 위해 코멘트를 간단하게 작성한 후 Create pull request버튼을 클릭한다.   

![이미지](https://github.com/shin930829/image/blob/master/img/13.GIF)  
>종찬이의 chat-server저장소에 코멘트와 함께 pull request 되었다.  

![이미지](https://github.com/shin930829/image/blob/master/img/14.GIF)  
>그럼 종찬이는 pull request된 것을 받아들여 Merge한다.  

![이미지](https://github.com/shin930829/image/blob/master/img/23.GIF) 
##4. 분석 기능
>소스코드를 분석하고 주석을 달았다.  

>Server.java파일
![이미지](https://github.com/shin930829/image/blob/master/30.GIF)  

>Client.java파일  
![이미지](https://github.com/shin930829/image/blob/master/31.GIF)  

##5. 새로운 기능
>###최재현
>**Client - 배경 이미지 변경 버튼 클릭 시**  
>각각의 버튼 선언 후 버튼 클릭 액션시 배경화면을 repaint 하여 각각의 모드별로 이미지 변경
```sh
      else if(e.getSource()==backgnd3_btn)  
      {
         main_img=new ImageIcon("3.jpg");
         contentPane.repaint();
      }
      else if(e.getSource()==backgnd2_btn)
      {
         main_img=new ImageIcon("2.jpg");
         contentPane.repaint();
      }
      else if(e.getSource()==backgnd1_btn)
      {
         main_img=new ImageIcon("1.jpg");
         contentPane.repaint();
      }
      else if(e.getSource()==return_btn)
      {
         main_img=new ImageIcon("main_sheet.jpg");
         contentPane.repaint();
      }
```
>###전종찬
>**Client**  
>바이트로 전환된 문자열과 서버에게 전달받은 키값을 바이트로 바꾼 값과 xor 연산  
```sh
public byte[] xor( byte[] data)
   {
      byte []key = xor.getBytes();
      
      final int orgLength = data.length;  
      final int keyLength = key.length; 
      \//XOR 연산
      final byte[] converted = new byte[orgLength];  
      for ( int i = 0 , j = 0 ; i < orgLength ; i++ , j++ )  
      {  
       converted[ i ] = ( byte ) ( data[ i ] ^ key[ j ] );  
       j = (j < keyLength - 1 ? j : 0);
       \//j의 값이 pwd문자열의 길이보다 커질경우 0부터 시작 아닐경우는 j의 값을 갖는다.
      }
     
      return converted ; //byte배열인 code를 String으로 변환하여 반환한다.
      }
```  
>**Client – text를 입력받는 부분에서 암호화**  
>입력받은 메세지를 바이트로 전환하여 xor 함수에 전달 후 반환값은 다시 string 값으로 전환   
>trim 함수를 통해 앞뒤공백을 제거해 오류가 나는 것을 막는다.  
```sh
public byte[] xor( byte[] data)
   {
           System.out.println("debug input message : "+ message_tf.getText().trim());
           encryption = new String(xor(message_tf.getText().trim().getBytes()));
           System.out.println("debug encryption message : " + encryption);
           send_message("Chatting/"+My_Room+"/"+encryption);
           message_tf.setText(" ");
           message_tf.requestFocus();
```  
>**Client – 채팅메세지를 받으면 복호화**  
```sh
      else if(protocol.equals("Chatting"))
      {
         System.out.println(" debug 2 ");
         String msg = st.nextToken();
         System.out.println(" debug 4 :"+ msg);
         //복호화 하는 부분
         decryption = new String(xor(msg.getBytes()));   
         System.out.println("debug decryption message : " + decryption);
         Chat_area.append(Message+" : "+decryption+"\n");
         System.out.println(" debug 3 ");
         scrollPane.getVerticalScrollBar().setValue(scrollPane.getVerticalScrollBar().getMaximum());
      }
```
>**Server – 키를 전달하는 기준**  
>- 방에 참가했을 때
```sh
                         else if(protocol.equals("JoinRoom"))
		  	 {
			   for(int i=0; i<room_vc.size(); i++)
			   {
				   RoomInfo r = (RoomInfo)room_vc.elementAt(i);
				   if(r.Room_name.equals(message))
				   {
					   //새로운 사용자를 알림
					   r.BroadCast_Room("Notice/< 알림/******* "+message
+"방에 "+Nickname+"님이 입장하셨습니다 ******* >");
					   //사용자 추가
					   r.Add_User(this);
					   send_Message("JoinRoom/"+message);
					   send_Message(key);
				   }
			   }
		   }
```
>- 방을 생성 했을 때
```sh
                           if(RoomCh) //방을 만들 수 있을 때
			   {
				   Random random = new Random();
				   RoomInfo new_room = new RoomInfo(message,this);
				   room_vc.add(new_room); // 전체 방 벡터에 방을 추가
				   // 11-28 JC 추가 : xor 랜덤 수를 생성하기
				   key = key_generate();
				   // 11-28 JC 추가 : xor_vc에 저장시켜 새로유저가 들어올 때 키를 나눠준다.
				   key_vc.add(key);
				   
				   send_Message("CreateRoom/"+message);
				   send_Message(key);
				   System.out.println(" new_room.BroadCast_Room");
				   new_room.BroadCast_Room("Notice/< 알림/******* "+message
+"방을 개설하였습니다 ******* >");
				   
				   BroadCast("New_Room/"+message);
			   }
```
