# CrashReporter.NET.Official 설치하기
* WPF 앱 프로젝트를 생성합니다.
* 솔루션 선택 후 마우스 우클릭 합니다.
* NugetPacket 관리를 선택합니다.
* ![image](https://user-images.githubusercontent.com/84366784/120730300-28407080-c51c-11eb-90ab-6623fa9f0f26.png)
* CreshReporter를 검색하고 설치합니다.
* https://github.com/ravibpatel/CrashReporter.NET
# TestCode
* 버튼을 누르면 Crash를 발생시킵니다.
* 발생한 Crash관련 정보를 저장합니다.
  
## App.xaml.cs 
* ReportCrash를 생성하고 초기 설정합니다.
``` csharp
    public partial class App : Application
    {
        private static ReportCrash _reportCrash;

        protected override void OnStartup(StartupEventArgs e)
        {
            base.OnStartup(e);
            AppDomain.CurrentDomain.UnhandledException += CurrentDomainOnUnhandledException;
            Application.Current.DispatcherUnhandledException += DispatcherOnUnhandledException;
            TaskScheduler.UnobservedTaskException += TaskSchedulerOnUnobservedTaskException;
            _reportCrash = new ReportCrash("Email where you want to receive crash reports")
            {
                Silent = true,
                IncludeScreenshot = true, //레포트에 스크린샷을 포함합니다.
                ShowScreenshotTab = true, //크래시 팝업 창에 스크린샷을 표시합니다.
                CaptureScreen = true, //모니터화면 전체를 캡쳐합니다.
            };
            _reportCrash.RetryFailedReports();
        }

        private void TaskSchedulerOnUnobservedTaskException(object sender, UnobservedTaskExceptionEventArgs unobservedTaskExceptionEventArgs)
        {
            SendReport(unobservedTaskExceptionEventArgs.Exception);
        }

        private void DispatcherOnUnhandledException(object sender, DispatcherUnhandledExceptionEventArgs dispatcherUnhandledExceptionEventArgs)
        {
            SendReport(dispatcherUnhandledExceptionEventArgs.Exception);
        }

        private static void CurrentDomainOnUnhandledException(object sender, UnhandledExceptionEventArgs unhandledExceptionEventArgs)
        {
            SendReport((Exception)unhandledExceptionEventArgs.ExceptionObject);
        }

        public static void SendReport(Exception exception, string developerMessage = "")
        {
            _reportCrash.Silent = false;
            _reportCrash.Send(exception);
        }

        public static void SendReportSilently(Exception exception, string developerMessage = "")
        {
            _reportCrash.Silent = true;
            _reportCrash.Send(exception);
        }
    }
```
## MainWindow.xaml
* 버튼을 추가합니다.
* 버튼 클릭 이벤트를 생성합니다.
``` xaml
    <Grid>
        <Button Content="Button" HorizontalAlignment="Left" VerticalAlignment="Top" Width="75" Click="Button_Click"/>
    </Grid>
```
## MainWindow.xaml.cs
* 버튼을 클릭하면 "Crash Test"예외를 발생시킵니다.
``` csharp
public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }

        private void Button_Click(object sender, RoutedEventArgs e)
        {
            throw new Exception("Crash Test");
        }
    }
```
* ![image](https://user-images.githubusercontent.com/84366784/120730813-4a86be00-c51d-11eb-852b-5e23718e12ab.png)
* ![image](https://user-images.githubusercontent.com/84366784/120730857-61c5ab80-c51d-11eb-9dfd-392329bf3c0e.png)
* ![image](https://user-images.githubusercontent.com/84366784/120730869-68ecb980-c51d-11eb-8af8-8f8ad0697448.png)
* "저장"을 클릭하면 html파일로 저장됩니다.
* **스크린샷은 현재 저장되지않습니다. 확인 후 수정하겠습니다.**
* ![image](https://user-images.githubusercontent.com/84366784/120731056-c254e880-c51d-11eb-811f-0e154a8367b2.png)