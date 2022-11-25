Welcome to the google-sms-retriever wiki!

## 一、背景

国内安卓手机只能通过添加短信读取权限来拦截手机短信，很多用户比较反感这种方式，感觉隐私和安全得不到保障。

**【SMS Retriever API和user-consent】**

海外版有google play服务的手机可以使用google提供的短信拦截api进行短信验证的自动填充，并且不需要添加短信读取权限。

google提供了两种方式：SMS Retriever API、 和 SMS User Consent API，本文只介绍SMS Retriever API



## 二、技术档案

    申请一次性同意以阅读SMS验证码

    https://developers.google.com/identity/sms-retriever/user-consent/request#java_2

    https://stackoverflow.com/questions/58726014/how-to-automatically-read-sms-in-android

    https://androidwave.com/automatic-sms-verification-android/


## 三、短信内容的要求

https://developers.google.com/identity/sms-retriever/choose-an-api


  | 短信检索器 | 短信用户同意
-- | -- | --
消息要求 | 唯一标识您的应用的 11 位哈希代码 | 至少包含一个数字的 4-10 位字母数字代码
发件人要求 | 无 | 发件人不得位于用户的联系人列表中
用户互动 | 无 | 点按一下即可批准

**所以，sms-retriever API 的短信内容必须包含唯一标识您的应用的 11 位哈希代码，**

**生成方式见：https://developers.google.com/identity/sms-retriever/verify#generating_a_one-time_code**



## 四、实现步骤

### 1、添加依赖

    implementation 'com.google.android.gms:play-services-auth:19.2.0'

    implementation 'com.google.android.gms:play-services-auth-api-phone:17.5.1'

### 2、获取用户手机号

   笔者的场景是短信验证码登录注册，用户需要先填入自己的手机号，所以这里不涉及，读者可自行阅读相关文档


### 3、开始监听

Start listening for SMS User Consent broadcasts from senderPhoneNumber

The Task<Void> will be successful if SmsRetriever was able to start

 SMS User Consent, and will error if there was an error starting.

**val task = SmsRetriever.getClient(context).startSmsUserConsent(senderPhoneNumber /* or null */)**

### 4、封装

笔者对相关方法进行了封装，见BaseOptActivity

package com.lyb.googlesmsretriever.opt;

import android.app.Activity;
import android.content.ActivityNotFoundException;
import android.content.Intent;
import android.content.IntentFilter;
import android.os.Bundle;
import android.util.Log;

import com.google.android.gms.auth.api.phone.SmsRetriever;
import com.google.android.gms.tasks.OnSuccessListener;
import com.google.android.gms.tasks.Task;
import com.lyb.googlesmsretriever.DeviceUtils;

public abstract class BaseOptActivity extends Activity implements OtpReceivedInterface{

    protected SmsBroadcastReceiver mSmsBroadcastReceiver;

    protected boolean isSmsReceiverRegistered;


    @Override
    protected void onCreate(Bundle savedInstanceState) {

        super.onCreate(savedInstanceState);

        initSmsReceiver();

    }

    private void initSmsReceiver(){

        mSmsBroadcastReceiver = new SmsBroadcastReceiver();

        mSmsBroadcastReceiver.setOnOtpListeners(BaseOptActivity.this);
    }

    private void registerSmsReceiver(){

        IntentFilter intentFilter = new IntentFilter(SmsRetriever.SMS_RETRIEVED_ACTION);

        registerReceiver(mSmsBroadcastReceiver, intentFilter,  SmsRetriever.SEND_PERMISSION,null ); //SmsRetriever.SEND_PERMISSION
        isSmsReceiverRegistered = true;
    }

    private void unRegisterSmsReceiver(){

        if(mSmsBroadcastReceiver != null && isSmsReceiverRegistered){

            unregisterReceiver(mSmsBroadcastReceiver);

            isSmsReceiverRegistered = false;
        }
    }

    /**
     * 监听短信，需要在发送短信后发起
     */
    protected void smsRetriever(){

        //没有google服务的手机，不执行监听

        if(!DeviceUtils.checkPlayServices(this)){

            return;
        }

        Task<Void> task = SmsRetriever.getClient(this).startSmsRetriever();

        task.addOnSuccessListener(new OnSuccessListener<Void>() {

            @Override
            public void onSuccess(Void aVoid) {

                // Successfully started retriever, expect broadcast intent

                //如果为空，初始化
                if(mSmsBroadcastReceiver == null){

                    initSmsReceiver();

                }

                //先反注册
                unRegisterSmsReceiver();

                //广播注册
                registerSmsReceiver();
            }
        });
    }

    @Override
    protected void onDestroy() {

        super.onDestroy();

        unRegisterSmsReceiver();

    }


    @Override
    public void onOtpTimeout() {

        unRegisterSmsReceiver();
    }

}

### 5、你只需要依赖，然后继承我的封装类，在发起短信发起监听，然后在回调方法获取短信，并自动填入就可以了。

通过短信验证码自动填充，可以做到对用户无感知的自动填充。

public class MainActivity extends BaseOptActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {

        super.onCreate(savedInstanceState);

        setContentView(R.layout.activity_main);
    
    }

    private void sendSMs(){
        
        //发送短信的代码
        //.....
        
        /**
         * 在发送短信后发起监听
         */
        smsRetriever();
    }

    @Override
    public void onOtpReceived(String otp) {

        if(otp.contains("xxxx")){

            //按照短信格式截取短信内的验证码
        }

    }
}

